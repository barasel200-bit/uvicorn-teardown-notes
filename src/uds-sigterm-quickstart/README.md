# Seeing uvicorn's SIGTERM teardown when it listens on a UNIX socket or an fd

A probe I run before an upgrade: start uvicorn on a UNIX domain socket (or an
adopted file descriptor with `--fd`), send `SIGTERM` to the parent, and watch
which process exits, when the socket disappears, and whether the old workers
were ever asked to finish.

Apps that bind with `uvicorn.run(..., uds="/run/web.sock")` or a gunicorn or
supervisor config that hands over `--fd` are the ones where this matters. On a
`--host/--port` bind the probe always works: uvicorn binds the port itself and
you can see `address already in use` right away. With a socket path or an fd the
socket already belongs to someone else, and quiet assumptions creep in.

```python
# probe.py - reports what the SIGTERM teardown actually waited for
import os, signal, socket, subprocess, sys, tempfile, time

sock_path = os.path.join(tempfile.mkdtemp(), "app.sock")

def is_socket(path):
    try:
        return os.stat(path).st_mode & 0o170000 == 0o140000
    except FileNotFoundError:
        return False

proc = subprocess.Popen(
    [sys.executable, "-m", "uvicorn", "app:app", "--uds", sock_path],
    cwd=os.path.dirname(__file__) or ".",
)
deadline = time.monotonic() + 15
while not is_socket(sock_path) and time.monotonic() < deadline and proc.poll() is None:
    time.sleep(0.1)

proc.send_signal(signal.SIGTERM)
started = time.monotonic()
proc.wait(timeout=30)
elapsed = time.monotonic() - started

print(f"exit={proc.returncode} teardown={elapsed:.2f}s path_left={is_socket(sock_path)}")

# A release that cannot bind its listening socket exits with STARTUP_FAILURE
# (3) and logs why; a clean stop exits 0.
```

`app:app` above is any ASGI app in the same directory. Exit code `3` comes from
`--uds` and `--fd` only when something else already holds the socket, so the
probe never waits for the 30 second timeout in that case.

```bash
$ python probe.py
exit=0 teardown=1.84s path_left=False
$ echo $?
0
```

What the output tells you:

- `exit=0` and a teardown that is long enough for your shutdown hooks is the
  happy case: SIGTERM reached the parent, the parent asked the workers, and the
  path went away when the last listener closed.
- `path_left=True` with `exit=0` means some process still holds the listening
  socket. Usually it is a worker that was not part of this parent (an old
  release that never got the signal), and the next start will need to bind the
  same path. Find the holder with `lsof -U | grep app.sock` in the same
  container or host.
- A very short teardown on a multi-worker setup means the parent stopped
  waiting; compare the per-worker `Finished server process` lines in stderr
  against the elapsed time.

The failure this probe caught for me is worth describing because it looks like
a healthy deploy. Retire a worker and start its replacement while the old
socket has already been closed by everyone. The replacement for a `--uds` bind
is not told to fail loudly when it cannot bind the path; the event loop creates
a fresh socket and binds the path to that instead of adopting the one the
supervisor passed. The startup log still says "Uvicorn running on unix socket
/run/web.sock". Requests reach whichever worker owns the real socket, and every
other worker believes it is serving traffic. The
[reproduction and fix discussion in uvicorn](https://github.com/barasel200-bit/uvicorn/pull/new/fix/uds-bind-on-startup)
goes through the code path line by line. Until the fix is in your pinned
version, run the probe after any rolling restart, and check `lsof` for more than
one listener on the path.

For `--fd` the same adoption happens through `socket.fromfd`, so the probe on
the supervisor side (the process that binds and passes the fd) should log the
listener's inode before and after each restart and diff them.

Run the probe once on the current release, save the output next to the
upgrade notes, and run it again on the new pin. The diff of those two outputs
is the part of the upgrade that matters most: the behaviour that changed
without the version saying so.

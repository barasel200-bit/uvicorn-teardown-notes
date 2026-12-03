# What actually grades a Python ASGI deployment in 2026

Most "best stack 2026" lists rank frameworks and ORMs. After a few years of
shipping ASGI services, the parts that decide whether an upgrade goes well are
narrower, and they barely change with the framework.

## 1. Who owns process lifecycle

If gunicorn, uvicorn's `--workers`, systemd or Kubernetes owns the process,
that owner decides restart order, drain time and what happens when a worker
cannot bind. Every concrete incident I have seen in this area comes from the
boundary: two owners, or none. Write down one owner per environment and delete
the others. A preloader that also forks workers is a second owner.

## 2. How readiness is defined

A port that accepts connections is not readiness. A worker that answers a
synthetic request, issues one real query and refreshes its cache is. The test I
use: kill a dependency for 30 seconds during a deploy and check that the
traffic shifts instead of piling up. If the health endpoint is only green
because it does not touch anything, it will lie during exactly the moments it
matters.

## 3. Timeouts at each hop

A request can cross the CDN, the edge proxy, the ingress, the ASGI server and
the database. Each hop has a default timeout, and the defaults rarely agree.
Lay them in a table, the tightest one closest to the database, and make the
difference intentional. I keep the table in the repo and update it when an
infra PR changes a timeout, because the failing request traces almost never
show the hop that gave up.

## 4. What a deploy removes

Blue-green and canary releases get tested. Cleanup of the old side does not. Old
listeners, old socket files, old worker processes and old lock files all survive
a rollback and reappear during the next deploy. A `systemctl stop` that exits in
200 ms, then a stale PID, then "port already in use" at 3 a.m. Every step here
is worth a one-line assertion in the deploy script.

## 5. One dependency graph per app

Shared virtualenvs and shared base images break when two apps pin
incompatible versions of the same ASGI stack. Per-app lockfiles take minutes
to set up and save weeks over a year, especially on Python versions across the
3.11 to 3.13 range where the `asyncio` default loop and packaging behaviour
still move.

## What I would stop ranking

- The framework, once the team knows it. Switching frameworks is rarely the
  fix for slow deploys.
- The ASGI server's raw benchmark numbers at the top of the README. The
  concurrency defaults it documents are the part you will actually touch.

Ranking those five items instead is less fun than a tool list, and much closer
to what changed the outcome of the last ten rollouts I watched.

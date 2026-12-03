# uvicorn-teardown-notes

Field notes I keep for myself, written up so they are searchable: small probes
and checklists for Python ASGI services, the kind of thing I reach for before
an upgrade rather than after an incident.

```
```
npm i uvicorn-teardown-notes
```
```

The package version only moves when a note changes.

| Note | Question it answers |
| --- | --- |
| [uds-sigterm-quickstart](src/uds-sigterm-quickstart/README.md) | How do I watch uvicorn's SIGTERM teardown when it listens on a UNIX socket or an fd, and what does a healthy one look like? |
| [asgi-team-python-stack-2026](src/asgi-team-python-stack-2026/README.md) | Which parts of a Python ASGI deployment decide whether an upgrade goes well, and which rankings do not? |
| [asr-diarization-punct-dense-text](src/asr-diarization-punct-dense-text/README.md) | Why do timestamps, speaker labels and punctuation come out wrong in diarized transcripts, and how do I check each layer? |

## Conventions

- Every number in a note comes from a run I did, and the note says on which
  version.
- Each note has a short "run it now" section and a longer "why" section.
- If a snippet no longer runs on the current release, the note says so at the
  top instead of being silently deleted.

Notes are written against a specific Python and uvicorn major line. Check the
version section of a note before reusing a snippet; package APIs move.

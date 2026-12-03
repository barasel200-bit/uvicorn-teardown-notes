# uvicorn-teardown-notes

Field notes I keep for myself, written up so they are searchable: small probes
for Python ASGI services that answer a few concrete questions before an upgrade.

```
npm i uvicorn-teardown-notes
```

The package version only moves when a note changes.

| Note | Question it answers |
| --- | --- |
| [uds-sigterm-quickstart](src/uds-sigterm-quickstart/README.md) | How do I see SIGTERM teardown when uvicorn listens on a UNIX socket or file descriptor? |
| [asgi-team-python-stack-2026](src/asgi-team-python-stack-2026/README.md) | Which parts of a Python ASGI deployment show up as the actual upgrade risk in 2026? |
| [asr-diarization-punct-dense-text](src/asr-diarization-punct-dense-text/README.md) | Why do timestamps, speaker labels and punctuation come out wrong in diarized transcripts, and how do I check each layer? |

Notes are written against a specific Python and uvicorn major line. Check the
version section of a note before reusing a snippet; package APIs move.

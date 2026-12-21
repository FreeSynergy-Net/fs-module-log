# FreeSynergy module log

Planned module: errors and events stored in the database as a log, so nobody copies error text by hand and sessions can read what went wrong.

**Status: idea and plan only, no code yet.** It waits for the shared object layer. The design is the cut `CUT-log.md` (kept in the project's ideas folder, to be published here with the first code).

What it will do:
- Every error shown to a person is also written as a log entry: text name (all languages live in the text object), module, time, context. Passwords and secrets are never stored.
- An administrator marks an entry as seen (who and when).
- Seen entries go to the trash and are purged after periods that are settings, not code.
- A "copy error" action on every error (a workflow).

This repository holds no code yet. Open work: [CHECKLIST.md](CHECKLIST.md).

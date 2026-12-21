# Checklist: fs-module-log

Open items to complete this repo. Tick the existing line when done.

- [ ] 22.12. Wait for object layer step 1 (host serves any kind sheet); no code before it
- [ ] 22.12. Kind `log-entry` extending Object: severity (standard vocabulary), text name, module, time, context, seen mark; create/list/show/trash/restore/purge come from the host
- [ ] 22.12. Kind `SeenMark` and command `log.mark-seen` (administrator right checked once at the door; who and when)
- [ ] 22.12. Command `log.write` with a fail-closed filter: values of kind secret are dropped, never stored
- [ ] 22.12. Follow the OpenTelemetry Logs data model (Timestamp, SeverityNumber/Text, Body = text-object name, Attributes = context, Resource = module); severity is the standard vocabulary, what a severity triggers is a profile
- [ ] 22.12. The door stamps `module` from the writer's link identity, never from the caller (security)
- [ ] 22.12. Context = the typed arguments of the text (MF2); unknown keys dropped; a per-argument personal mark masks values for AI/bot seats over MCP
- [ ] 22.12. A `tracing` Layer stores only WARN and above events that carry a text-object name field, fields filtered to the text's arguments; other events only as a counter per module; `log.write` stays for the error display and services
- [ ] 22.12. Flood floor: the same (module, text name, context) inside a data window raises a repeat count and last time on the existing row
- [ ] 22.12. Hard size cap as data: drop the oldest info first, errors last, write one entry saying so; retention per severity profile (info may expire unseen, errors never by time)
- [ ] 22.12. Seen is per person (one mark per administrator, shown as seen by); a setting says whether the first mark or all marks start retention
- [ ] 22.12. OTLP import/export as a plain mapping later
- [ ] 22.12. Settings profile: `log.retention.seen-to-trash` and `log.retention.trash-to-purge` (durations as data, defaults shipped as data; unseen entries never expire)
- [ ] 22.12. Retention as a workflow over module commands on a schedule (list seen older than X, trash, purge)
- [ ] 22.12. Error display step writes every shown error as a log entry (one place, the error display component) with text name, module, time, context
- [ ] 22.12. Workflow `copy-error` offered on every error (copies rendered text, module, time, context)
- [ ] 22.12. Read access for sessions and controllers through the MCP door (read right only; they never set seen marks)
- [ ] 22.12. Later kinds extending `log-entry`: audit entry (vault keeps its own writer and rules), event entry
- [ ] 22.12. Publish the cut in this repo with the first code

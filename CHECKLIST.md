# Checklist: fs-module-log

Open items to complete this repo. Tick the existing line when done.

- [ ] 22.12. Wait for object layer step 1 (host serves any kind sheet); no code before it
- [ ] 22.12. Kind `log-entry` extending Object: severity (profile), text name, module, time, context, seen mark; create/list/show/trash/restore/purge come from the host
- [ ] 22.12. Kind `SeenMark` and command `log.mark-seen` (administrator right checked once at the door; who and when)
- [ ] 22.12. Command `log.write` with a fail-closed filter: values of kind secret are dropped, never stored
- [ ] 22.12. Severity as profiles (error, warning, info); a new level = a new profile
- [ ] 22.12. Settings profile: `log.retention.seen-to-trash` and `log.retention.trash-to-purge` (durations as data, defaults shipped as data; unseen entries never expire)
- [ ] 22.12. Retention as a workflow over module commands on a schedule (list seen older than X, trash, purge)
- [ ] 22.12. Error display step writes every shown error as a log entry (one place, the error display component) with text name, module, time, context
- [ ] 22.12. Workflow `copy-error` offered on every error (copies rendered text, module, time, context)
- [ ] 22.12. Read access for sessions and controllers through the MCP door (read right only; they never set seen marks)
- [ ] 22.12. Later kinds extending `log-entry`: audit entry (vault keeps its own writer and rules), event entry
- [ ] 22.12. Decide: group repeated errors in the display by (module, text name) with a count, rows stay
- [ ] 22.12. Decide: whitelist of context keys per text object (the secret filter is only the floor)
- [ ] 22.12. Publish the cut in this repo with the first code

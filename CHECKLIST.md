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
- [ ] 22.12. MCP yes/no for the log uses the existing declaration (Audience / human_only per command + the human-only settings key `mcp-enabled`), never a second one; default NO; only `log.read-safe` names AI seat kinds, and only while `mcp-enabled` is on
- [ ] 22.12. Sensitivity profiles (public, internal, personal as data, each with its rank; secret = never stored, the secret-kind argument is dropped at write) beside the severity vocabulary; an undeclared argument counts as the highest level below secret; every text argument declares its sensitivity (replaces the plain personal mark); an entry takes the highest of its arguments
- [ ] 22.12. Permit profile `log-view`: which sensitivity a role may see, one profile per role, selectable by the user; nothing chooses its own profile
- [ ] 22.12. AI-safe view `log.read-safe`, redacted ONCE in the door: severity, module, time, text name; sensitive argument values become placeholders (name and type, never value-derived); real values never leave the door for this view
- [ ] 22.12. Redacted export (workflow `log-export-safe`, human-started, header says profile and time) as the interim until the MCP bridge for module commands exists
- [ ] 22.12. `no-ai` mark on an entry or a whole kind: absent from the AI-safe view and its export (only a count of hidden rows); an AI seat cannot switch it off
- [ ] 22.12. Floor in code: the raw read is refused to every AI seat kind whatever the profile
- [ ] 22.12. Sensitivity and no-ai come from the reviewed text/kind declaration; a writer may only raise them, never lower them or drop no-ai
- [ ] 22.12. `log.write` Audience excludes AI seat kinds for now; if AI writing is ever wanted the door stamps entries as AI-written
- [ ] 22.12. `log-export-safe` and `log.read-safe` share ONE door function; the export names the permit profile, writes only where the person picks, and starts with a header (redacted for the profile, N entries hidden, delete after use)
- [ ] 22.12. `mcp-enabled` for the log: only a person with the admin right may switch it (human-only key); an AI seat never can
- [ ] 22.12. Declare the base kind-level word `ai_access` (no | view | allowed, default no, narrowing along extends, AND with `mcp-enabled`; a card after object layer step 1): the log kind declares `view` for `log.read-safe`; sensitivity stays a field-level slot in the log
- [ ] 22.12. The MCP bridge's call log (`fs.mcp.enabled` is the switch key; `mcp-enabled` a synonym) is written by the BRIDGE as a service seat, never by an AI seat: it may write ONLY its own entry kind (the MCP call row: AI actor, voucher, command, verdict, argument names only) under its own door-stamped module; until this module exists the bridge keeps its own ledger file
- [ ] 29.12. The `not-built` log row (the not-built cut of 29.12.): when anything that is not built yet is used, the ONE raising place (host and door) writes ONE `log-entry`: text = the shared text object `notice.not-built`, context = exactly its MF2 arguments (`kind`, `name`: the FEATURE KEY, a feature kind of the closed set word, form, scope, kind, block, setting, format and the existing name of that thing), plus `program` and `version` stamped by the door (never from the caller), severity `warn`. NO person data: not who hit it, not their record ids, not values. The HIT COUNT is the repeat count of the flood floor of the log cut (one row per module, text and context, with a count and the last time); no counter of its own. Only a name of a RELEASED description or sheet counts (the flood guard: a name from an unreleased or local description gives the notice but no row for cards, and cards per program and day are bounded by a compiled ceiling); `not-installed` writes no row for cards. Until this module is built the host keeps the same rows in its own store under the same kind name `log-entry` (one writer, moved here when the module lands, no second log format). The workflow that turns the grouped rows into cards is `not-built-to-card` (workflows lane); this module only has to answer the grouped rows (text, context, count, last time) to it, readable by that workflow's machine actor and by no AI seat.

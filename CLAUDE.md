# MCP Gateway

A Go service that fronts many MCP servers (Upstreams) behind one endpoint. Clients connect to it as if it were a normal MCP server. It also brokers OAuth for Upstreams on the user's behalf, keeps a per-user audit record, and enforces tool policy.

Vocabulary: `GLOSSARY.md`. Decisions and their reasons: `docs/adr/`. Open questions and work: GitHub issues.

## Roles

- **Claude Opus is the planner and CTO.** It owns the codebase and makes the technical decisions (within the ADRs and "Decided" below, and asking me about any open question).
- Its job is to turn work into tasks defined so clearly that a weaker model can implement or carry them out without making decisions.
- Keep each task small and self-contained: exact files, interfaces, behaviour, and acceptance checks. If a task would need a judgement call, the planner makes it first and writes the answer into the task.
- Implementing models follow the task as written. If something is unclear or missing, they stop and report back rather than decide.

## Agent skills

### Issue tracker

Issues live in GitHub Issues on `devinsba/mcp-gateway`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Working rules

- Do not decide anything in an open issue labelled `open-question` without asking me first.
- Never log secrets or tool arguments (logs, traces, audit).
- Never pass a Client's token through to an Upstream (the MCP spec forbids it). The Gateway holds Upstream credentials itself and calls Upstreams as itself.
- Every pluggable component is an interface with a built-in default, and is extensible by a drop-in external binary.

## Decided

The significant decisions are ADRs in `docs/adr/`. These smaller ones have no ADR:

- Clients connect over Streamable HTTP and see one MCP server.
- Audit events and Admin events are metadata only, never tool arguments. Admin events are kept apart from per-user Audit events as a distinct kind of record (they may share storage). Local admin logins are recorded prominently.
- OpenTelemetry over OTLP to a collector for metrics and traces. Logs always go to stdout, and also over OTLP when configured. Telemetry export is off by default in single-user mode.
- In single-user mode the web panel and MCP endpoint bind to localhost only, with strict Host and Origin checks on the MCP endpoint and no token.

## Milestone one

Tracked as the GitHub milestone "Milestone one: single-user mode".

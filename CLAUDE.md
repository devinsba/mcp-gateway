# MCP Aggregator

A Go service that aggregates, proxies and routes MCP servers behind one endpoint. Clients connect to it as if it were a normal MCP server. It also brokers OAuth for upstream servers on the user's behalf, keeps a per-user audit log, and can disable specific tools.

Full design: `docs/DESIGN.md`. If this file and the design doc disagree, ask before choosing.

## Roles

- **Claude Opus is the planner and CTO.** It owns the codebase and makes the technical decisions (within the "Decided" section, and asking me about anything under "Open").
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

- Do not decide anything under "Open" below without asking me first.
- Never log secrets or tool arguments (logs, traces, audit).
- Never pass a client's token through to an upstream server (the MCP spec forbids it). The gateway holds upstream tokens itself and calls upstreams as itself.
- Every pluggable component is an interface with a built-in default, and is extensible by a drop-in external binary.

## Decided

**Modes.** One binary serves single-user (local) and multi-user (shared, self-hosted) modes. Config selects backends.

**Client side.** Clients use Streamable HTTP and see one MCP server. Every tool is always exposed under its server-prefixed name. There are no bare-name aliases and no decision model. Policy and audit run on the prefixed tool.

**Tool discovery.** Call `tools/list` on each upstream. Cache per user and per server (lists can differ by caller). Refresh on the list-changed notification and on a short expiry.

**Tool policy (router, before a call reaches the upstream).**
- Rules target users, groups or roles. A rule for everyone is the global rule.
- Default-deny: new tools stay hidden until allowed.
- Explicit deny always wins.
- Each approved tool's name, description and schema is pinned by hash. If an upstream changes it, hide it until re-approved and log a drift event.
- Denied calls are logged with the decision and the matching rule.

**Auth, multi-user.** The gateway is its own OAuth 2.1 authorization server and federates login to any generic OIDC provider (Keycloak is only the default example). Canonical user ID is issuer + subject, never email. A local admin account (direct login, outside OIDC) bootstraps and serves as break-glass. Admin can also come from a configurable claim, role or group.

**Upstream credentials (hybrid).**
- Upstreams with OAuth that allow acting for the user: store a refresh token, mint short-lived access tokens, verify and refresh where possible. Respect per-user, per-client consent and exact redirect_uri matching.
- Upstreams without OAuth: store a user-supplied static credential.
- Static credentials have an admin-set per-upstream lifetime cap; users may choose shorter. They are deleted at expiry with no advance warning. The user gets an agent-readable "credential expired, reconnect" error on next use, and the deletion is an audit event.

**Secret backend.** One interface in every mode. The protocol copies the Git credential helper protocol (key-value lines on stdin/stdout, actions get/store/erase, plus our own `list` extension). Default ships with the OS keychain, probed at startup, falling back to a plain text file (deliberately unencrypted). Multi-user uses the same interface (Vault or OpenBao as a helper binary is a candidate). Shared mode refuses to start on the plaintext fallback.

**Isolation.** Launcher interface. Default is plain side processes. Agent Substrate (one sandbox per user and per server) is the multi-user implementation. The aggregator always launches local upstreams itself and never connects to already-running ones.

**Database.** Repository interface over SQLite by default, using a Go SQL query builder. Config only. Credentials live in the secret store. Relational only for now.

**Audit log.** Metadata only, no arguments. Admin actions are logged as admin events, separate from per-user activity. Local admin logins are logged prominently.

**Observability.** OpenTelemetry with OTLP for metrics and traces to a collector. Logs always go to stdout, and also over OTLP when configured. Telemetry export is off by default in single-user mode.

**Single-user mode.** No login. The web panel and MCP endpoint bind to localhost only, with strict Host and Origin checks and no token. Same default-deny and drift quarantine as multi-user, with one-click approve in the local panel showing a diff.

## Milestone one

Single-user mode only. Upstreams are local servers over stdio or HTTP/SSE, launched as plain side processes. Remote upstreams, OAuth proxying, static-key remote upstreams and multi-user mode come later.

## Open (ask me first)

- Where the audit log is stored and how it is made tamper-evident.
- The remote OAuth flow: connect UX, callback location, consent records, scopes.
- Upstream failure handling: timeouts, crashes, restarts, list changes mid-session.
- Multi-user secret key shape (user + upstream server onto the helper attributes) and where expiry lives.
- Which SQL query builder.
- Verifying Agent Substrate's details against its docs (earlier research used a landing page).
- Whether HashiCorp Vault's licence matters, or to use OpenBao.
- Rate limiting, and how resources, prompts, sampling and elicitation are handled beyond tools.

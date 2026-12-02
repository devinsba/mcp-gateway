# MCP Aggregator: Design Decisions

## Overview

An MCP server aggregator, proxy and router that also routes and proxies OAuth flows on behalf of the user. It keeps an audit log of actions per user, and it can disable specific tools on the MCP servers it serves.

## Sandboxing

**Question:** How should individual MCP servers be sandboxed?

**Decision:** Use Agent Substrate (ate.dev), which was researched earlier for the CerebrAI project. Each sandbox is scoped to one user and one MCP server.

**Launcher interface:** Isolation sits behind the pluggable launcher interface. Substrate, with one sandbox per user and server, is the multi-user implementation. Plain side processes are the single user default, and other launchers can be dropped in as external binaries.

**Why it fits:**

- Every action maps cleanly to a single user and a single server, which simplifies audit logging.
- Each sandbox only ever needs that one user's credential for that one server, injected at the egress gateway, so the MCP server itself never holds raw tokens.
- Substrate's suspend and resume lets idle sandboxes sleep and wake quickly, which offsets the cost of many mostly idle sandboxes. This is based on the project's own claims and is still to be verified against its docs.

## Tool disabling

**Question:** Where does disabling a specific tool happen?

**Decision:** In the router, before a call reaches the sandbox. A disabled tool is blocked and logged regardless of what the MCP server inside the sandbox does.

**Policy model:** Rules target users, groups or roles taken from the OIDC token. A rule that targets everyone acts as a global rule.

- Default-deny: new tools stay hidden until an admin allows them for a group.
- An explicit deny always wins over any allow.
- Each approved tool's name, description and schema is pinned by hash. If an upstream changes it, the tool is hidden until an admin re-approves it, and a drift event is logged.
- Denied calls are logged with the policy decision and the rule that matched.

## OAuth and credentials

**Question:** Does the aggregator act as the OAuth client for each upstream server, or pass the user through to each provider's own flow?

**Decision:** A hybrid approach.

- **Upstream servers with OAuth that support acting on the user's behalf:** store a refresh token in the vault and mint short-lived access tokens on demand.
- **Upstream servers without OAuth:** pass through a user-supplied static credential, such as an API key or personal token, and store it in the vault.

**Vault considerations:**

- Encrypt per user, so a leak of one record does not expose everyone.
- Refresh tokens can rotate or be revoked, so the router needs a clean failure path that tells the user to reconnect.
- The audit log should record each token use and refresh.

## Credential expiry

**Question:** What happens to static credentials that never expire on their own?

**Decision:** An expiry policy enforced on our side. Credentials are deleted from the vault once they reach their expiration date, and the deletion is recorded as an audit event.

**Notification:** There is no advance warning. The user is notified the next time they try to use the deleted credential.

## Admin controls

**Question:** Who decides how long credentials last?

**Decision:** An admin sets the lifetime per upstream server, as a cap rather than an exact value. Users can choose a shorter lifetime but never a longer one.

**Audit logging:** Admin actions, such as changing lifetimes or disabling tools, are logged as admin events, separate from per-user activity.

## Technology choices

**Language:** Go, probably. It suits a proxy that juggles many upstream connections, produces static binaries, and matches the cloud-native ecosystem Agent Substrate lives in.

**Authentication:** A generic OIDC configuration, so any OIDC provider can be used. Keycloak was the first candidate, but it is now just a default option rather than a dependency. The provider is only the front door: it authenticates users, while upstream tokens stay in our own vault.

- The canonical user ID should be the issuer plus subject pair, never email, since emails can change and differ across providers.
- A local admin account with direct login, outside OIDC, bootstraps the system and serves as a break-glass account if the provider is down or misconfigured.
- The admin role can also be granted through a claim, role or group in the OIDC token. The claim name and value that mean admin are configurable, since providers differ.
- Local admin logins should be logged prominently in the audit log, since they bypass the normal identity path.

**Token storage:** HashiCorp Vault, which offers encryption at rest, per-path access policies, and leases with TTLs that map onto the admin-set expiry caps. Its own audit device can complement the per-user audit log.

## Client connection and tool naming

**Client connection:** Clients connect to the aggregator as if it were a normal MCP server and behave the same way they would with any other. The fan-out to upstream servers is hidden behind it.

**Tool naming:** Each upstream tool is exposed under a server-prefixed name. Every tool is always exposed under its prefixed name. There are no bare-name aliases and no decision model, so a call can never be routed to the wrong server. Policy and audit run on the prefixed tool.

**Decision model:** Dropped. The earlier idea of a pluggable decision model (such as TypeSafe's Jev or an open weight model) to resolve bare tool names is superseded by the always-prefixed rule.

## Tool discovery

**Mechanism:** The MCP spec includes a tools/list request, so the router discovers each upstream server's tools by calling it. Servers can also send a notification when their tool list changes, if they advertise that capability.

**Caching:** The tool list is cached per user and per server, not globally. The list is requested inside an authenticated session, and a server may return different tools for different callers, since some users may not have access to some tools. This also matches the one-sandbox-per-user-and-server model.

- Fetch the list when a sandbox starts and cache it, so an idle sandbox does not need to wake just to show the tool list.
- Refresh on the server's change notification and on a short expiry, since a user's permissions can change upstream.
- Admin-disabled tools are filtered out of the cached list before a client ever sees it.
- If a server's list proves identical for everyone, sharing its cache across users is a possible later optimization.

## Single user deployment

**Question:** How does the design change when it is deployed locally for a single user, rather than as a shared or self-hosted service?

**Decision:** The same binary serves both modes. The vault sits behind an interface, and startup configuration chooses the backend.

- **Shared deployments:** HashiCorp Vault or OpenBao.
- **Single user, local:** the operating system keychain where one is available.
- **Fallback:** where no keychain is available, a plain text file. It is deliberately not encrypted.

**What single user mode removes:** There is no multi-tenancy, so no per-user isolation to enforce and no admin versus user split. There is no admin user or password in single user mode: the web panel and admin tools are available directly, with no login. An external OIDC provider is probably not needed.

**Network binding:** In single user mode the web panel binds to localhost only, never to 0.0.0.0 or any other interface, since there is no login.

**Front door:** The MCP endpoint also binds to localhost only and checks the Host and Origin headers. There is no token. The accepted risk is that any local process can call the tools, so the header checks must be strict and tested.

**Policy in single user mode:** The same default-deny and drift quarantine as multi-user. New or changed tools stay hidden until approved with one click in the local panel, which shows a diff of what changed.

**Pluggable secret backend:** The keychain is the preferred local backend, and the secret backend is pluggable through external binaries. A user can point the configuration at any binary, such as a wrapper around a password manager, and that binary provides the actual storage for secrets. The protocol copies the Git credential helper design: the aggregator runs the configured binary with an action as its first argument, passes key-value attributes on stdin, and reads key-value attributes back from stdout.

- **Actions:** get, store, and erase, as in Git. A list action is added as our own extension for admin tooling, since Git has none.
- **Payloads:** input is a list of key-value lines ended by a blank line, with no quoting. Git's standard attributes include protocol, host, path, username and password, which could map onto the user, the upstream server and the credential type. A password expiry attribute in Unix time lines up with the delete-on-expiry policy, and a refresh token can accompany an access token, which matches the hybrid OAuth model.
- **Errors:** for store and erase the helper's output is ignored, and failures are reported on stderr. A helper silently ignores any operation it does not support.
- **Trust:** the helper runs with the user's permissions and sees every secret, so the configuration that names it should be protected like the secrets themselves. Pass the helper only what it needs, and never log what it returns.

**Suggestions, not yet decided:**

- Create the fallback file with owner-only permissions, such as 0600 on Unix.
- Log a warning at startup whenever the plaintext fallback is active.
- Check the Host and Origin headers on the web panel to guard against malicious web pages reaching it.

## Shared secret backend interface

**Decision:** Multi-user deployments use the same secret backend interface as single user mode, so the interface stays the same in every mode. HashiCorp Vault or OpenBao becomes one more implementation behind it.

**Open points:**

- Git's attributes are built around a URL-like key, so for multi-user the key needs to carry both the user and the upstream server. Decide how to map these onto the existing attributes or add custom ones.
- Vault's leases and TTLs do not fit a plain store and get. The expiry policy probably stays in the aggregator, with the backend only storing and deleting.
- The Vault or OpenBao integration could ship as a helper binary speaking the same protocol, instead of being built into the core.

## Milestone one: single user mode

**Decision:** The first implementation milestone is getting single user mode working.

**Upstream scope:** Only upstream servers that can run locally, over either stdio or HTTP with server-sent events. Remote servers and their OAuth proxying come later.

**Process ownership:** For local servers, the aggregator always launches the server itself. It never connects to an already-running one.

**Launching and containerization:** For milestone one, upstream servers run as plain side processes, with no containerization. The launcher is a pluggable component, so the containerization choice can be swapped in later without changing the rest of the router. The plain process launcher is the built-in default.

**Extension mechanism and defaults:** Every pluggable component is extended by dropping in a binary. Each interface also ships with a built-in default implementation.

**Database access:** Storage sits behind a repository interface, so the rest of the system never touches a database directly. The SQL implementation uses one of the Go query builders, which smooths over dialect differences between databases. Which query builder is still to be chosen. An object store or key-value backend, such as MongoDB, DynamoDB or Cassandra, might be built later, but the project sticks with relational databases for now.

**Query builder candidates:** Links to review before choosing one. Star counts and release activity have not been verified for any of them, so check each project's recent commits.

- [sqlc](https://github.com/sqlc-dev/sqlc): generates type-safe Go from SQL you write. Strong type safety and few allocations, but you write SQL per dialect.
- [Squirrel](https://github.com/Masterminds/squirrel): a fluent builder that composes queries in Go, with a placeholder format option for different databases. No schema management.
- [goqu](https://github.com/doug-martin/goqu): a feature-rich builder built with multiple dialects in mind. Not intended to be an ORM.
- [Jet](https://github.com/go-jet/jet): a type-safe builder with code generation and automatic result mapping.
- [Bob](https://github.com/stephenafamo/bob): supports PostgreSQL, MySQL and SQLite, with optional code generation similar to sqlc.
- [Awesome Go SQL](https://github.com/veqryn/awesome-go-sql): a curated list of Go SQL libraries with example use cases.

Built-in defaults:

- **Secret store:** the default distribution always ships with the OS keychain implementation. At startup it detects whether the keychain can be used, and falls back to the plain text file if it cannot.
- **Launcher:** plain binary execution, as a side process.
- **Database:** SQLite, holding configuration. Credentials stay in the secret store, and the audit log is not necessarily stored in the database. Where the audit log lives is still open.

**Suggestions, not yet decided:**

- Keep milestone one small: the localhost-only web panel, the secret backend interface with the keychain and plain text file implementations, tool discovery with prefixed names, and per-tool disabling in the router.
- Each server's config holds a command, arguments and environment. Secrets are injected into the process environment at launch from the secret backend, not stored in the config file.
- Add a restart policy for crashes, so a failing server does not loop forever.
- Launching is the natural place to add sandboxing later, by wrapping the process in a container.
- The launcher interface could be roughly: start a server with its command, environment and secrets, return its transport, stop it, and report its health.
- A Docker, Podman or Agent Substrate launcher could be dropped in as an external binary, without changing the core.

## Observability

**Decision:** Metrics and tracing both use OpenTelemetry, exported over OTLP to an OpenTelemetry collector. The collector handles routing to whatever backend a deployment uses.

**Logging:** Logs are shipped to standard out and, when OTLP is configured, to the collector as well. Standard out stays on even when OTLP is set up, so a local run is readable without logging into a logging backend.

**Single user mode:** Telemetry export is optional and off by default, so nobody needs a collector just to run it locally.

**Suggestions, not yet decided:**

- Useful signals include per-server health and restarts, tool call counts, latency and error rates, and tool list cache hits. Traces can follow one client call through the router to the upstream server.
- Logs and traces must never contain secrets or full tool arguments, since those can hold tokens or private data.
- Keep observability separate from the audit log, which is a security record.
- Structured logs through the standard library's slog package are the suggested library, which is not yet decided.

## Open items

- Audit log design: entries record metadata only, with no tool arguments, and include denied calls with the policy decision. Still open: where the log is stored and how it is made tamper-evident.
- Verification of Agent Substrate's details against its documentation, since the earlier research relied mostly on its landing page.
- Whether users get any advance warning before a credential is deleted, if the no-warning decision is revisited.
- HashiCorp Vault's licensing: it moved to the Business Source License, and an open source fork called OpenBao exists. Decide whether this matters for the project. If OpenBao is chosen, it has an official Helm chart (with GPG and Cosign verification) and a separate community operator, whose maturity needs checking. Keeping data private still depends on configuration: auto-unseal against a cloud KMS, TLS everywhere, network policies, and tight per-path policies.

# MCP Gateway

A service that sits in front of many MCP servers and presents them to clients as one MCP server, applying tool policy, brokering credentials and keeping an audit record on the way through.

## Language

### Parties

**Gateway**:
The product as a whole: the single MCP server that **Clients** connect to, which fronts many **Upstreams**.
_Avoid_: Aggregator, proxy, MCP Aggregator

**Router**:
The part of the **Gateway** that decides whether a call may reach an **Upstream** and forwards it there.
_Avoid_: Proxy, dispatcher

**Client**:
An MCP client (an agent or app) connected to the **Gateway**.
_Avoid_: Caller, consumer

**Upstream**:
An MCP server that the **Gateway** fronts and forwards calls to.
_Avoid_: MCP server (for this meaning), backend, sandbox, downstream

**Launcher**:
The component that starts and stops an **Upstream**, either as a plain side process or inside a **Sandbox**. It reports only whether the process is alive; MCP-level health is the **Gateway**'s job.
_Avoid_: Runner, spawner, supervisor

**Launch spec**:
The resolved data the **Gateway** hands a **Launcher** to start one **Upstream instance**: its Upstream name and user, command, args, environment and **Credential slot** values. The **Launcher** never reads the **Secret backend** itself.
_Avoid_: Launch config, upstream definition

**Upstream instance**:
One running **Upstream** for one Upstream name and one user. In **Single-user mode** each **Upstream** has exactly one, shared by every **Client**.
_Avoid_: Upstream process, replica

**Upstream state**:
Where one **Upstream instance** stands, shown in the panel and named in the errors a **Client** gets: Starting, Running, Restarting (waiting out its backoff after a failure), Failed (gave up after repeated failures, down until the user restarts it), Needs credential (a **Credential slot** has no value) or Stopped (the user stopped it; saved in its **Upstream entry**, so it stays stopped across **Gateway** restarts until the user starts it). Only a Running **Upstream**'s tools are listed.
_Avoid_: Status, health

**Liveness probe**:
The request the **Gateway** sends each Running **Upstream instance** every 30 seconds to check that it still answers: MCP `ping` when the session negotiated a spec version before 2026-07-28, and `server/discover` when it negotiated 2026-07-28 or later (that version removes `ping`). Three misses in a row restart the **Upstream**.
_Avoid_: Ping (for this meaning), health check, heartbeat

**Upstream entry**:
The saved configuration of one **Upstream**: its name, how the **Gateway** launches and reaches it, its **Credential slots**, and whether the user has stopped it. Its name is chosen once by the user and never changes.
_Avoid_: Server config, upstream definition

**Sandbox**:
The isolation unit a **Launcher** creates to run one **Upstream** for one user.
_Avoid_: Container, upstream

### Secrets

**Secret backend**:
The single interface through which the **Gateway** stores, reads, lists and erases secrets, in every mode.
_Avoid_: Vault, secret store, keystore

**Secret helper**:
An external binary that implements the **Secret backend** by speaking the Git credential helper protocol.
_Avoid_: Credential helper plugin, vault

**Plaintext fallback**:
The default **Secret backend**'s deliberately unencrypted file, used in **Single-user mode** when the **Keychain probe** fails. It must be owner-only (0600, in a directory no one else can write); otherwise the **Gateway** refuses to start. While it is active the **Gateway** warns at startup, in the panel and with a **System event**.
_Avoid_: Insecure store, file backend

**Keychain probe**:
The check the default **Secret backend** runs once at startup to decide between the OS keychain and the **Plaintext fallback**. On Linux the session bus must be reachable without autolaunch, the Secret Service provider already running, and its collection present and unlocked; on macOS the default keychain must exist and be unlocked. It then stores, reads back and erases a sentinel item. Every step has a 5-second deadline and the whole probe 15 seconds; any failure means fallback, or refusal to start when the keychain is required. Never re-run while the **Gateway** runs.
_Avoid_: Keychain check, health check

**Keychain service**:
The service name under which the **Gateway** stores its items in the OS keychain, `mcp-gateway` by default and set by `--keychain-service`; each secret's key is the item's account. Changing it moves nothing.
_Avoid_: Keychain namespace, keychain prefix

**Keychain migration**:
The all-or-nothing startup move of every secret from the **Plaintext fallback** into the OS keychain once the **Keychain probe** succeeds. If any secret clashes, fails to store or fails to read back, nothing moves and the **Plaintext fallback** stays active; on success the plaintext file is deleted.
_Avoid_: Secret import, upgrade

**Upstream credential**:
A secret the **Gateway** holds and uses to call an **Upstream** as itself. A **Client**'s own token is never one.
_Avoid_: Pass-through token, user token

**Static credential**:
An **Upstream credential** the user supplies by hand, for an **Upstream** without OAuth.
_Avoid_: API key (as the generic term), PAT

**Credential slot**:
A named place in an **Upstream entry** for one **Static credential**, saying where the **Gateway** puts its value when it launches or calls the **Upstream**. The entry holds the slot; only the **Secret backend** holds the value.
_Avoid_: Secret reference, secret placeholder

**Credential lifetime cap**:
The admin-set maximum lifetime of a **Static credential** for one **Upstream**, in **Multi-user mode** only. A user may choose a shorter lifetime, never a longer one. In **Single-user mode** there is no cap and no lifetime: a **Static credential** lives until the owner deletes it.
_Avoid_: TTL, expiry policy

### Modes

**Single-user mode**:
A **Gateway** deployment that serves exactly one person, with no login and no admin/user split.
_Avoid_: Local mode, desktop mode

**Multi-user mode**:
A **Gateway** deployment that serves many people, each signing in and each with their own credentials and tool access.
_Avoid_: Shared mode, self-hosted mode, server mode

**Local origin check**:
The test every request to a **Single-user mode** **Gateway**, panel or **Client** endpoint, must pass before anything else handles it: its Host names the **Gateway**'s own loopback address and port, and its Origin, if it has one, is the **Gateway**'s own. It is what stops web pages, by DNS rebinding or cross-site requests, from reaching the panel or calling tools; local processes that send no Origin are an accepted risk.
_Avoid_: Localhost protection, CSRF check, Host check

### Tools and policy

**Prefixed tool name**:
The name under which a **Client** sees an **Upstream**'s tool: the **Upstream**'s name, `__`, then the tool's own name (`github__create_issue`). It is at most 128 characters; a longer one is cut to 119 characters plus `_` and 8 hex characters of a SHA-256 of the full name. It is the only name a tool is ever exposed or called by.
_Avoid_: Alias, bare name, namespaced tool

**Rule**:
A statement that allows or denies one **Prefixed tool name** for a target: a user, group, role or everyone.
_Avoid_: Permission, ACL entry, toggle

**Global rule**:
A **Rule** whose target is everyone.
_Avoid_: Default rule

**Approval**:
The act that pins a tool's **Pinned definition** by hash, once for the whole **Gateway**, keyed by its **Prefixed tool name**. It stores the hash and the **Pinned definition** itself. A tool is served only while its live hash equals the approved hash; a tool with no matching **Approval** is hidden from every **Client**, whatever the **Rules** say.
_Avoid_: Enable, allow (for this meaning)

**Pinned definition**:
The part of an **Upstream**'s tool that an **Approval** covers and the **Gateway** serves: its original name, title, description, inputSchema, outputSchema and annotations, as canonical JSON (RFC 8785). Its hash is SHA-256, stored as `v1:` plus hex. Icons and `_meta` are not part of it and are never served.
_Avoid_: Tool definition (for this meaning), approved schema, fingerprint

**Drift**:
A change by an **Upstream** to an approved tool's **Pinned definition**, so its live hash no longer matches its **Approval**. The tool is hidden until it is re-approved, or until the **Upstream** changes it back.
_Avoid_: Schema change, mutation

**Tool state**:
Where one tool stands for policy in **Single-user mode**, shown in the panel instead of **Rules**: New (no **Approval** and no deny), Approved (live hash matches its **Approval**, served), Drifted (live hash differs, hidden), Denied (a deny **Global rule**, hidden whatever its **Approval**) or Missing (it has an **Approval** or a deny but isn't in its **Upstream**'s current tool list, or the **Upstream** isn't Running). The owner moves a tool between states with Approve, Re-approve, Revoke, Deny and Undeny.
_Avoid_: Status, toggle, enabled/disabled

**Drift diff**:
What the panel shows for a drifted tool: each JSON pointer path in the **Pinned definition** that was added, removed or changed, with old and new values and, for strings, the changed words highlighted. Invisible characters are shown as escapes.
_Avoid_: Schema diff, changeset

**Needs-you queue**:
The web panel page that lists what is waiting on the owner in **Single-user mode**: New and Drifted tools (not Denied ones) and Failed or Needs credential **Upstreams**. Each item opens beside the list, a New tool with its whole **Pinned definition** and a Drifted one with its **Drift diff**.
_Avoid_: Inbox, approvals page, notifications

### People and records

**Local admin**:
The break-glass admin account that signs in directly to the **Gateway**, outside the identity provider.
_Avoid_: Root, superuser, bootstrap user

**Audit event**:
A metadata-only record of one thing a user did through the **Gateway**, such as a tool call or a denied call.
_Avoid_: Log entry, log line

**Admin event**:
A metadata-only record of an admin action, such as changing a **Rule**, an **Approval** or a **Credential lifetime cap**, kept apart from **Audit events**.
_Avoid_: Admin log, audit event (for this meaning)

**System event**:
A metadata-only record of something the **Gateway** or an **Upstream** did on its own, with no person behind it, such as **Drift** or an **Upstream** crashing, restarting or failing. Unlike other writes to the **Audit record**, a System event about an **Upstream** failure fails open: if it can't be written, the restart goes ahead and the failure is logged.
_Avoid_: Admin event or audit event (for this meaning)

**Audit record**:
The append-only record that holds every **Audit event**, **Admin event** and **System event**, each marked with its kind.
_Avoid_: Audit log, event log

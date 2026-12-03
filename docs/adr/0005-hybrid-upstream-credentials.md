# Hybrid Upstream credentials, held by the Gateway

The Gateway holds Upstream credentials itself and calls Upstreams as itself; a Client's own token is never passed through (the MCP spec forbids it). Upstreams whose OAuth allows acting for the user get a stored refresh token from which the Gateway mints short-lived access tokens, verifying and refreshing where possible, with per-user per-client consent and exact redirect_uri matching. Upstreams without OAuth get a Static credential the user supplies.

## Consequences

- Static credentials have an admin-set Credential lifetime cap per Upstream; users may choose shorter, never longer.
- At expiry a Static credential is deleted with no advance warning, and the deletion is an Audit event. On next use the user gets an agent-readable "credential expired, reconnect" error.
- In Single-user mode Static credentials have neither a Credential lifetime cap nor a lifetime: they never expire and live until the owner deletes them. The cap and expiry above apply to Multi-user mode (decided in [Single-user policy surface](https://github.com/devinsba/mcp-gateway/issues/35)).

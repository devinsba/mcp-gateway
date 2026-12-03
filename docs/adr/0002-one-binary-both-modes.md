# One binary for single-user and multi-user mode

The same binary serves single-user mode and multi-user mode; startup configuration selects the mode and which backend implements each interface (Secret backend, Launcher, repository).

## Consequences

Single-user mode removes things rather than adding them: no login, no admin/user split, no OIDC, and the web panel and MCP endpoint bind to localhost only with strict Host and Origin checks and no token. Every feature must work, or deliberately switch off, in both modes.

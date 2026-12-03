# Multi-user isolation: Agent Substrate, one Sandbox per user and Upstream

In multi-user mode each Upstream runs in an Agent Substrate (ate.dev) Sandbox scoped to one user and one Upstream, behind the Launcher interface. Every action then maps to a single user and a single Upstream, which keeps audit simple; each Sandbox only ever needs that one user's credential for that one Upstream, injected at the egress gateway, so the Upstream never holds raw tokens; and Substrate's suspend and resume offsets the cost of many mostly-idle Sandboxes.

## Consequences

Tool lists are fetched when a Sandbox starts and cached, so an idle Sandbox need not wake just to show its tools. If an Upstream's list proves identical for everyone, sharing its cache across users is a possible later optimisation.

Substrate's details are still to be verified against its documentation (https://github.com/devinsba/mcp-gateway/issues/16). If that contradicts this decision, reopen it.

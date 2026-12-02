# Tool policy in the Router: default-deny, deny wins, hash-pinned Approval

Tool policy is enforced in the Router, before a call reaches an Upstream, so it holds whatever the Upstream does. A tool is visible to a Client only when it has a current Approval and a Rule allows it for that Client; an explicit deny Rule always wins over any allow. Approval pins the tool's name, description and schema by hash, once for the whole Gateway; if an Upstream changes any of them (Drift), the tool is hidden everywhere until re-approved and a drift event is recorded. Denied calls are recorded with the decision and the matching Rule.

## Consequences

- Rules target users, groups or roles; a Rule for everyone is a Global rule.
- In single-user mode the panel's one-click approve both pins the tool and allows it for everyone, and shows a diff of what changed.
- Tool lists are discovered with `tools/list`, cached per user and per Upstream (lists can differ by caller), refreshed on the list-changed notification and on a short expiry, and filtered by policy before a Client sees them.

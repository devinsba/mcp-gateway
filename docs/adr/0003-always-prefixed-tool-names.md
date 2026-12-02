# Every tool is exposed only under its prefixed tool name

Each Upstream tool is exposed to Clients only under its Prefixed tool name (the Upstream's name followed by the tool's name). There are no bare-name aliases, so a call can never be routed to the wrong Upstream, and policy and audit always run on the prefixed name.

## Considered Options

- **Bare-name aliases resolved by a pluggable decision model** (e.g. a small or open-weight model picking the Upstream for an ambiguous bare name). Dropped: it makes routing non-deterministic and lets a policy or audit record refer to a name that could mean different tools.

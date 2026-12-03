# The Secret backend copies the Git credential helper protocol

Every mode uses one Secret backend interface, and external Secret helpers speak a copy of the Git credential helper protocol: the Gateway runs the configured binary with an action (`get`, `store`, `erase`, plus our own `list` extension for admin tooling) as its first argument, writes key-value lines ended by a blank line on stdin, and reads key-value lines from stdout.

## Consequences

- For `store` and `erase` the helper's output is ignored and failures go to stderr; a helper silently ignores operations it does not support.
- The helper runs with the user's permissions and sees every secret, so the configuration naming it must be protected like the secrets. Pass it only what it needs and never log what it returns.
- Multi-user backends (Vault or OpenBao) are one more implementation behind the same interface.

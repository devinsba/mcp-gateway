# OS keychain by default, plaintext fallback only in single-user mode

The default distribution ships an OS keychain Secret backend, probed at startup. If the keychain can't be used, it falls back to a plain text file that is deliberately not encrypted. Multi-user mode refuses to start on the plaintext fallback.

## Consequences

- The plaintext file must be owner-only (0600, in a directory no one else can write) and the Gateway warns whenever it is active; once the keychain becomes usable, a Keychain migration moves every secret into it. Details: [Plaintext fallback hardening](https://github.com/devinsba/mcp-gateway/issues/29).
- The probe and keychain library (zalando/go-keyring, CGO-free) are settled in [Keychain library and probing](https://github.com/devinsba/mcp-gateway/issues/36).

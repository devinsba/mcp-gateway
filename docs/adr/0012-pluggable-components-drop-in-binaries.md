# Every pluggable component is an interface with a built-in default and a drop-in binary

Each pluggable component (Secret backend, Launcher, and any later ones) is a Go interface with a built-in default implementation, and can also be extended by dropping in an external binary named in configuration.

## Consequences

Built-in defaults: OS keychain with plaintext fallback (Secret backend), plain side process (Launcher), SQLite (repository).

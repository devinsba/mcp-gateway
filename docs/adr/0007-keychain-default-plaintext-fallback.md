# OS keychain by default, plaintext fallback only in single-user mode

The default distribution ships an OS keychain Secret backend, probed at startup. If the keychain can't be used, it falls back to a plain text file that is deliberately not encrypted. Multi-user mode refuses to start on the plaintext fallback.

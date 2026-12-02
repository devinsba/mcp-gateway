# Go OS keychain libraries and headless probing

Research for [#22](https://github.com/devinsba/mcp-gateway/issues/22), feeding the keychain library ticket under the Wayfinder map [#18](https://github.com/devinsba/mcp-gateway/issues/18). Context: ADR 0006 (the Secret backend copies the Git credential helper protocol, with `get`/`store`/`erase` plus a `list` extension) and ADR 0007 (OS keychain by default, probed at startup, with a plaintext fallback in single-user mode only).

This file reports facts. It does not choose a library.

Researched 2026-12-02. Versions and dates come from the Go module proxy (`proxy.golang.org/<module>/@v/list` and `.info`). Behaviour comes from reading each module's source at the version named. "Verified here" means it was checked by running code in this session: a Linux container, Go 1.27, cross-compiling with `CGO_ENABLED=0`.

## Summary table

| Library | macOS | Windows | Linux | CGO_ENABLED=0 cross-build (verified here) | List support | Latest release (proxy) |
|---|---|---|---|---|---|---|
| [`zalando/go-keyring`](https://github.com/zalando/go-keyring) | runs `/usr/bin/security` as a subprocess | Credential Manager via `danieljoos/wincred` | Secret Service via `godbus/dbus/v5` | darwin, windows and linux all build | v0.2.8: no. `ListUsers(service)` is on master (unreleased, 2026-11-24) | v0.2.8, 2026-03-23 |
| [`99designs/keyring`](https://github.com/99designs/keyring) | cgo (`99designs/go-keychain`) | `wincred` | Secret Service (`gsterjov/go-libsecret`, pure Go), KWallet, keyctl, pass, encrypted file | builds, but the Keychain backend is **silently left out** on darwin (`//go:build darwin && cgo`) | `Keys()` | v1.2.2, 2022-12-19 (no commits since) |
| [`byteness/keyring`](https://github.com/byteness/keyring) (maintained fork of 99designs) | cgo (`byteness/go-keychain` and `noamcohen97/touchid-go`) | `wincred`, Windows Hello | Secret Service, KWallet, keyctl, oo7 file, pass, passage, 1Password, Proton Pass | darwin **fails** (`touchid-go: build constraints exclude all Go files`); windows and linux build | `Keys()` | v1.16.3, 2026-11-30 |
| [`keybase/go-keychain`](https://github.com/keybase/go-keychain) | cgo, SecItem API | none | `secretservice` subpackage (pure Go, `keybase/dbus`) | not tested; cgo on darwin | `GetGenericPasswordAccounts(service)` | v0.0.1, 2025-02-27; master 2026-11-02 |
| [`danieljoos/wincred`](https://github.com/danieljoos/wincred) | none | pure Go (`x/sys/windows` lazily loading `advapi32.dll`) | none | builds everywhere (no-op stubs off Windows) | `List()`, `FilteredList(filter)` (CredEnumerate) | v1.2.3, 2025-10-02 |
| [`lexfrei/keychain`](https://github.com/lexfrei/keychain) | Security.framework via `ebitengine/purego` (no cgo), or optionally `/usr/bin/security` | inline advapi32, chunked past 2560 B | Secret Service via `godbus/dbus/v5` | darwin, windows and linux all build | no (only Set/Get/Delete) | v1.2.0, 2026-09-03 |
| [`go-macos/keychain`](https://github.com/go-macos/keychain) | Security.framework via purego, generic-password items only | none | none | darwin builds | no (only Set/Get/Delete) | v0.3.1, 2026-10-23 |
| [`Fabianexe/purekeychain`](https://pkg.go.dev/github.com/Fabianexe/purekeychain) | purego | none | none | not tested | not checked | v1.0.1, 2025-05-26 |
| [`jsipprell/keyctl`](https://github.com/jsipprell/keyctl) | none | none | kernel keyring, raw syscalls | pure Go | reads keyring contents | v1.0.3, 2021-10-18 (master 2021-12-08) |
| [`docker/docker-credential-helpers`](https://github.com/docker/docker-credential-helpers) | helper binary, cgo (`darwin && cgo`) | helper binary, pure Go | helper binary, cgo with `pkg-config: libsecret-1`; also `pass` | darwin and linux helpers need cgo | protocol has a `list` action | v0.9.13, 2026-11-10 |

Building blocks: [`godbus/dbus/v5`](https://github.com/godbus/dbus) v5.2.4 (2026-10-13) is pure Go. [`ebitengine/purego`](https://github.com/ebitengine/purego) v0.11.3 (2026-11-01) lists macOS amd64 and arm64 as Tier 1 and documents running with `CGO_ENABLED=0` (its [README](https://github.com/ebitengine/purego/blob/v0.11.3/README.md), "Supported Platforms").

### What "CGO" means for a static, cross-compiled binary

- The Go docs say cgo "is disabled by default when cross-compiling" (`cmd/cgo` [doc.go](https://pkg.go.dev/cmd/cgo)). A cgo darwin build therefore needs a macOS SDK and toolchain, in practice a macOS build host.
- **Pure Go everywhere** (verified here with `CGO_ENABLED=0` for darwin/arm64, windows/amd64 and linux/arm64): `zalando/go-keyring`, `lexfrei/keychain`, `go-macos/keychain` (darwin), `danieljoos/wincred`, `godbus/dbus/v5`.
- **`99designs/keyring` with `CGO_ENABLED=0` on darwin** compiles, but `go list` shows only `array.go config.go file.go keyring.go pass.go prompt.go tilde.go`. The Keychain backend disappears without any error.
- **`byteness/keyring` on darwin** does not compile without cgo.

## Per-library notes

### zalando/go-keyring (v0.2.8, plus master at 2026-11-24)

- API: `Set/Get/Delete/DeleteAll(service, user)`. Values are `string`. Source: [keyring.go](https://github.com/zalando/go-keyring/blob/v0.2.8/keyring.go).
- **macOS** ([keyring_darwin.go](https://github.com/zalando/go-keyring/blob/v0.2.8/keyring_darwin.go)):
  - It execs `/usr/bin/security`.
  - `Set` pipes `add-generic-password -U -s … -a … -w <base64>` into `security -i` on stdin, so the secret is not in argv.
  - The value is base64-encoded with a `go-keyring-base64:` prefix.
  - **Limit:** `Set` returns `ErrSetDataTooBig` when the whole command line exceeds 4096 bytes (master tightens this to 4095 and notes that a longer line is split by `security -i`, which "can hide a failed add (#153)"). Because of base64, that leaves roughly 3 KB of secret, less the length of the service and account.
  - `Get` runs `find-generic-password -s … -wa …`.
  - Master adds `ListUsers`, which runs `security default-keychain` then `security dump-keychain <path>` and parses the `svce` and `acct` attributes.
- **Windows** ([keyring_windows.go](https://github.com/zalando/go-keyring/blob/v0.2.8/keyring_windows.go)):
  - Generic credential with target name `service:user`, through `wincred`.
  - Rejects passwords over 2560 bytes and services of 512 bytes or more.
  - `DeleteAll` and master's `ListUsers` call `wincred.List()` (every credential) and filter by prefix in Go.
- **Linux/BSD** ([keyring_unix.go](https://github.com/zalando/go-keyring/blob/v0.2.8/keyring_unix.go), [secret_service.go](https://github.com/zalando/go-keyring/blob/v0.2.8/secret_service/secret_service.go)):
  - Connects with `dbus.SessionBus()`. godbus can autolaunch, see the probing section below.
  - Uses the `login` collection, else the `default` alias.
  - Calls `Unlock` before every search.
  - Opens sessions with the `"plain"` algorithm.
  - `handlePrompt` calls `Prompt.Prompt("")` and then blocks on `<-promptSignal` **with no timeout**. A Secret Service that shows an unlock prompt nobody can answer (a headless session) can therefore hang the caller.
  - The README expects the `login` collection to exist.
- **Verified here:** in a container with no `DBUS_SESSION_BUS_ADDRESS`, no `/run/user/<uid>`, and `dbus-daemon` installed but not `dbus-launch`, `keyring.Get` returned `exec: "dbus-launch": executable file not found in $PATH` (`*exec.Error`) in about 160 µs.

### 99designs/keyring (v1.2.2) and byteness/keyring (v1.16.3)

- **99designs:** the last tag and the default-branch head are both v1.2.2 (2022-12-19). The byteness README calls 99designs "an abandoned project" and describes itself as "a maintained fork" ([README](https://github.com/byteness/keyring/blob/v1.16.3/README.md)).
- **byteness:** tags v1.16.1, v1.16.2 and v1.16.3 all came in November 2026. Its `go.mod` declares `go 1.27` and pulls in the 1Password SDKs (with wazero/extism), protobuf and touchid-go.
- API: `keyring.Open(Config)` returns a `Keyring` with `Get/Set/Remove/Keys/GetMetadata`. `Keys()` lists the keys in the configured keyring or collection.
- **Init side effect:** in both libraries, the Secret Service and KWallet backends call `dbus.SessionBus()` inside the package's `init()` ([secretservice.go](https://github.com/byteness/keyring/blob/v1.16.3/secretservice.go), [kwallet.go](https://github.com/byteness/keyring/blob/v1.16.3/kwallet.go)). Importing the package on Linux therefore tries to connect, or autolaunch, a session bus at program start.
- **Secret Service collection:** the backend uses a collection named after `ServiceName`, not the default one. If it does not exist, it calls `CreateCollection`. On GNOME that asks the user for a new keyring password.
- **keyctl backend** ([keyctl.go](https://github.com/byteness/keyring/blob/v1.16.3/keyctl.go)): pure Go through `x/sys/unix`. It uses a named keyring under a configurable scope (user, session, …), and `Keys()` reads the keyring and describes each key.
- **Windows backend:** no chunking. The 2560-byte blob limit below applies.
- **macOS backend:** byteness supports Touch ID for custom keychains only. Its README says "Touch ID is requested only when the OS reports that keychain as locked".

### keybase/go-keychain

- **macOS:** cgo over the SecItem API, with `GetGenericPasswordAccounts(service)` for listing.
- **Linux `secretservice` subpackage:**
  - Supports both the `plain` and `dh-ietf1024-sha256-aes128-cbc-pkcs7` session algorithms.
  - Has a configurable session-open timeout (default 10 s).
  - `PromptAndWait` has a 30 s timeout ([secretservice.go at master](https://github.com/keybase/go-keychain/blob/master/secretservice/secretservice.go)).
- Only one tag exists (v0.0.1). Master was updated 2026-11-02.

### danieljoos/wincred (v1.2.3)

- Pure Go: `windows.NewLazySystemDLL("advapi32.dll")` ([sys.go](https://github.com/danieljoos/wincred/blob/v1.2.3/sys.go)).
- Exposes `CredRead/CredWrite/CredDelete/CredEnumerate`. `FilteredList` passes a prefix filter to CredEnumerate.
- It does not wrap `CredGetSessionTypes`. That function can be called through `x/sys/windows` in the same way.

### lexfrei/keychain (v1.2.0) and go-macos/keychain (v0.3.1)

These are newer cgo-free libraries. They are young and have little production use. lexfrei's README says: "Not yet battle-tested … no production mileage yet". Neither offers a list operation. Claims from lexfrei's [README](https://github.com/lexfrei/keychain/blob/v1.2.0/README.md), reported as the project states them:

- **macOS, native mode:** sets a trust-all ACL through the deprecated `SecAccess`/`SecACL` APIs. For an unsigned or ad-hoc-signed binary (the default `go build` output), it says items are bound to the cdhash, so "a rebuilt copy can no longer read what it stored".
- **macOS, `WithSecurityCLI()`:** items go through `/usr/bin/security` into the `apple-tool` partition. They stay readable across rebuilds, but "any process of the user reads them without a prompt".
- **Windows:** values are chunked past 2560 B.
- **Linux:** locked or missing collections return `ErrLocked`/`ErrUnavailable` "rather than hanging, and no prompt is ever shown". Only gnome-keyring is tested in CI. The README says KWallet and KeePassXC "prompt for an interactive unlock that is impractical to drive headless".

### docker-credential-helpers (v0.9.13)

This is the closest existing design to the Secret helper in ADR 0006: separate helper binaries driven by an action name. Its actions are `store`, `get`, `erase`, `list` and `version` ([credentials.go](https://github.com/docker/docker-credential-helpers/blob/v0.9.13/credentials/credentials.go)). Build requirements:

- `osxkeychain`: `//go:build darwin && cgo`.
- `secretservice`: `//go:build (linux || openbsd) && cgo` with `#cgo pkg-config: libsecret-1`.
- `wincred` and `pass`: pure Go.

## Value size limits

| Store | Limit | Source |
|---|---|---|
| Windows Credential Manager, `CredentialBlob` | `CRED_MAX_CREDENTIAL_BLOB_SIZE` = 5×512 = **2560 bytes** | [CREDENTIALW](https://learn.microsoft.com/en-us/windows/win32/api/wincred/ns-wincred-credentialw) ([doc source](https://github.com/MicrosoftDocs/sdk-api/blob/docs/sdk-api-src/content/wincred/ns-wincred-credentialw.md)) |
| Windows generic `TargetName` | `CRED_MAX_GENERIC_TARGET_NAME_LENGTH` = 32767 characters, case-insensitive | same |
| macOS via `/usr/bin/security -i` (zalando) | about 4 KB per command line, including base64 of the value, so roughly 3 KB of secret | zalando source (above) |
| macOS SecItem API (cgo or purego) | Apple documents no generic-password size limit. lexfrei's table says "none (API)" | lexfrei README (not an Apple source) |
| Linux kernel keyring, `user` key type | payload up to 32,767 bytes. Per-user quota `maxbytes` defaults to 20,000 bytes and `maxkeys` to 200 for non-root users | [keyrings(7)](https://man7.org/linux/man-pages/man7/keyrings.7.html) |
| Linux kernel keyring, `big_key` type | up to 1 MiB | keyrings(7) |
| Secret Service | the D-Bus spec sets no limit (secret is a byte array) | [org.freedesktop.Secrets.xml (libsecret copy)](https://github.com/GNOME/libsecret/blob/main/libsecret/org.freedesktop.Secrets.xml) |

An OAuth refresh token or JSON credential bundle can exceed 2560 bytes. On Windows that means either chunking across several credentials (as lexfrei does) or a size error (as zalando's `ErrSetDataTooBig` and CredWrite do).

## Listing (the Secret backend's `list` action)

- **Windows:** `CredEnumerate` takes a filter that is "a name prefix followed by an asterisk", e.g. `FRED*` ([CredEnumerateW](https://github.com/MicrosoftDocs/sdk-api/blob/docs/sdk-api-src/content/wincred/nf-wincred-credenumeratew.md)). It returns `ERROR_NOT_FOUND` when nothing matches, and `ERROR_NO_SUCH_LOGON_SESSION` in a network logon.
- **Secret Service:** `SearchItems(attributes)` on the service or a collection, then read each item's `Attributes` property. Neither call returns a Prompt, though secrets of locked items are not readable ([interface XML](https://github.com/GNOME/libsecret/blob/main/libsecret/org.freedesktop.Secrets.xml)). zalando master, 99designs/byteness `Keys()` and keybase all use this approach.
- **macOS:**
  - SecItem `SecItemCopyMatching` with `kSecReturnAttributes` and match-limit all (keybase `GetGenericPasswordAccounts`).
  - Or `security dump-keychain` (zalando master). `dump-keychain` reads the whole default keychain.
- **Kernel keyring:** `KEYCTL_READ` on a keyring returns its key IDs. `KEYCTL_DESCRIBE` returns the type and description of each key.

## Probing whether the keychain is usable

### Linux: Secret Service

How the session bus is found (godbus v5.2.4, [conn.go](https://github.com/godbus/dbus/blob/v5.2.4/conn.go) and [conn_other.go](https://github.com/godbus/dbus/blob/v5.2.4/conn_other.go)):

1. `$DBUS_SESSION_BUS_ADDRESS`.
2. Otherwise `/run/user/<uid>/bus`, or `/run/user/<uid>/dbus-session`.
3. Otherwise, for `SessionBus()`, `ConnectSessionBus()` and `SessionBusPrivate()`, it **runs `dbus-launch`** and calls `os.Setenv` with the address it prints. `dbus-launch` starts a new bus daemon as a side effect.

`SessionBusPrivateNoAutoStartup()` skips step 3 and returns `dbus: couldn't determine address of session bus` instead.

Probe steps that, per the interface definition, never return a Prompt object:

- `org.freedesktop.DBus.NameHasOwner("org.freedesktop.secrets")`: is a provider running? `ListActivatableNames` shows whether one *can be started*. gnome-keyring installs a D-Bus activation file (`Name=org.freedesktop.secrets`, `Exec=gnome-keyring-daemon --start --foreground --components=secrets`, [service file](https://github.com/GNOME/gnome-keyring/blob/main/daemon/org.freedesktop.secrets.service.in)), so the first call to the name starts the daemon.
- `Service.ReadAlias("default")`: returns `/` when there is no default collection.
- The collection's `Locked` property.
- `OpenSession`.

In the interface, the methods that return a Prompt are `CreateCollection`, `Unlock`, `Lock`, `Collection.Delete`, `CreateItem` and `Item.Delete`. A probe that calls only the read-only methods, with `CallWithContext` deadlines, cannot cause a dialog.

Git Credential Manager documents the same headless constraints ([secretservice-headless.md](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/secretservice-headless.md), [credstores.md](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/credstores.md)):

- It needs a session bus, a provider "running, or able to start on demand", and an unlocked default collection.
- "Starting the bus or provider is not the same as unlocking a collection."
- After a reboot or provider restart the collection must be unlocked again.
- "Installing a terminal pinentry program alone does not make a provider's graphical prompts work headlessly."
- Over SSH, the client must reach the same session bus as the provider.

How each environment shows up:

- **Headless server or SSH without a user bus:** no address, so `dbus-launch` runs or fails. With `NoAutoStartup` the error is immediate.
- **SSH on a systemd host:** `dbus-user-session` gives a `/run/user/<uid>/bus` socket, so a bus exists. The keyring may still be locked, because it is unlocked at graphical login (PAM) and not by SSH.
- **Containers:** there is usually no bus at all. Docker's default seccomp profile also blocks `add_key`, `keyctl` and `request_key` "to prevent containers from using the kernel keyring, which is not namespaced" ([Docker seccomp docs](https://github.com/docker/docs/blob/main/content/manuals/engine/security/seccomp.md)).
- **WSL:**
  - systemd is the default only for the current Ubuntu installed by `wsl --install`. Other distributions use WSL init unless `systemd=true` is set in `wsl.conf` ([WSL systemd docs](https://github.com/MicrosoftDocs/WSL/blob/main/WSL/systemd.md)). Without systemd there is usually no user bus.
  - A Linux binary in WSL cannot call the Windows Credential Manager directly. GCM's documented WSL setup instead runs the Windows `git-credential-manager.exe` through interop ([wsl.md](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/wsl.md)).
- **KWallet, KeePassXC, oo7:** each can provide `org.freedesktop.secrets`. Its unlock UX is its own.

### Linux: kernel keyring

- Probe: `keyctl(KEYCTL_GET_KEYRING_ID, KEY_SPEC_USER_KEYRING, 0)`. It fails with EPERM/ENOSYS when seccomp blocks the call.
- **Persistence:** keys live in kernel memory ("in-kernel key management and retention facility", [keyrings(7)](https://man7.org/linux/man-pages/man7/keyrings.7.html)).
  - The user and user-session keyrings stay alive only "so long as there are processes running with that real UID" ([user-session-keyring(7)](https://man7.org/linux/man-pages/man7/user-session-keyring.7.html)).
  - The persistent keyring expires after `persistent_keyring_expiry` ([persistent-keyring(7)](https://man7.org/linux/man-pages/man7/persistent-keyring.7.html)).
  - Nothing survives a reboot, so the kernel keyring cannot be a durable credential store.

### macOS

- **Keychain types** ([TN3137: On Mac keychain APIs and implementations](https://developer.apple.com/documentation/technotes/tn3137-on-mac-keychains)):
  - There are two implementations, the file-based keychain and the data protection keychain.
  - The data protection keychain "is only available in a user login context". It also needs keychain-access-group entitlements authorized by a provisioning profile, which a plain command-line tool does not have without an app-like bundle.
  - Daemons "must target the file-based keychain".
  - The `security` CLI "is primarily focused on the file-based keychain".
  - Since macOS 26.4 a keychain file may depend on a protected entropy file in `/var/db/SystemKeys`.
- **Prompts on the file-based keychain:**
  - A locked keychain makes Keychain Services show the "Unlock Keychain" dialog. A missing keychain shows "Keychain Not Found".
  - `SecKeychainSetUserInteractionAllowed(false)` makes such calls return `errSecInteractionRequired` instead. It is deprecated since macOS 10.10 and affects other Keychain Services clients in the process until it is turned back on ([doc](https://developer.apple.com/documentation/security/seckeychainsetuserinteractionallowed(_:))).
  - `SecKeychainGetStatus` reports locked, readable or writable status. It is also deprecated since 10.10 ([doc](https://developer.apple.com/documentation/security/seckeychaingetstatus(_:_:))).
- **Prompts on SecItem:**
  - `kSecUseAuthenticationUIFail` returns `errSecInteractionNotAllowed` instead of prompting. It is deprecated since macOS 11 in favour of `LAContext.interactionNotAllowed`.
  - `kSecUseAuthenticationUISkip` silently skips items that need authentication.
- **Item ACLs:**
  - `security add-generic-password` takes `-T appPath` for trusted apps and `-A` for "any application … without warning (insecure, not recommended!)" ([security(1)](https://github.com/apple-oss-distributions/Security/blob/main/SecurityTool/macOS/security.1)).
  - Items written by `/usr/bin/security` (zalando) are reached through that tool, so access does not change when the gateway binary is rebuilt. lexfrei's README says such items can then be read by any process of the user without a prompt.
  - Items written in-process are tied to the binary's code identity. For an unsigned or ad-hoc-signed binary that means a "wants to use your confidential information" style access prompt or a denial after each rebuild (lexfrei README; not checked against an Apple source here).
- **SSH sessions:** these have no GUI, so a locked login keychain cannot be unlocked by a dialog. `security unlock-keychain [-p password] [keychain]` is the documented CLI unlock. **Not verified on hardware here:** the exact error the CLI path returns over SSH. The Apple-documented codes for "interaction needed" are `errSecInteractionNotAllowed` and `errSecInteractionRequired`.

### Windows

- **Probe:** `CredGetSessionTypes(CRED_TYPE_MAXIMUM, …)` returns, for each credential type, the highest persistence the current logon session allows ([doc](https://github.com/MicrosoftDocs/sdk-api/blob/docs/sdk-api-src/content/wincred/nf-wincred-credgetsessiontypes.md)):
  - `CRED_PERSIST_NONE` when the type is unsupported or disabled by policy.
  - At least `CRED_PERSIST_LOCAL_MACHINE` is needed for credentials that survive logoff.
  - The call has no side effects. Generic credentials have no UI path in CredRead, CredWrite or CredEnumerate.
- **SSH and network logons:** CredWrite, CredEnumerate and CredGetSessionTypes all fail with `ERROR_NO_SUCH_LOGON_SESSION`, because "Network logon sessions do not have an associated credential set" ([CredWriteW](https://github.com/MicrosoftDocs/sdk-api/blob/docs/sdk-api-src/content/wincred/nf-wincred-credwritew.md)). GCM: Credential Manager "does not work over a network/SSH session … Connecting by Remote Desktop doesn't suffer from this limitation" ([credstores.md](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/credstores.md)). Cygwin users report the same symptom ([cygwin list](https://inbox.sourceware.org/cygwin/CAAeU+QwQk2+yGNTTvG6Z+LkJH6YjACGrtqG71sPF7fui4YgwfA@mail.gmail.com/T/)).
- **Persistence values** ([CREDENTIALW](https://github.com/MicrosoftDocs/sdk-api/blob/docs/sdk-api-src/content/wincred/ns-wincred-credentialw.md)):
  - `SESSION`: the logon session only.
  - `LOCAL_MACHINE`: this computer, all logon sessions of the user.
  - `ENTERPRISE`: also roams with the user's profile.

### A side-effect-free probe, step by step

These are the facts above as a sequence, not a recommendation.

| Environment | Read-only probe | What a failure looks like |
|---|---|---|
| Linux | connect with no autolaunch → `NameHasOwner` / `ListActivatableNames` → `ReadAlias("default")` → `Locked`; all with deadlines | no bus address; name absent and not activatable; alias `/`; `Locked=true` |
| Windows | `CredGetSessionTypes` → `[CRED_TYPE_GENERIC] >= CRED_PERSIST_LOCAL_MACHINE` | `ERROR_NO_SUCH_LOGON_SESSION` (SSH); `CRED_PERSIST_NONE` (policy) |
| macOS | keychain status, or a SecItem query with UI disallowed | `errSecInteractionNotAllowed` / `errSecInteractionRequired` / no such keychain |

A write-and-delete round trip with a sentinel item is the only end-to-end check. On Linux it is safe only once `Locked=false` is confirmed, since `CreateItem` can return a Prompt.

## Open points this research did not settle

- What zalando's `security` CLI path returns over SSH with a locked login keychain, and whether `security show-keychain-info` can trigger a dialog. Both need a test on a real Mac.
- How the cdhash and ACL behaviour of in-process (purego/cgo) keychain items affects a self-updating gateway binary. That depends on code-signing plans.
- Which of the young purego libraries (lexfrei, go-macos, Fabianexe) is mature enough to depend on.
- Primary-source hosts unreachable from this session (learn.microsoft.com, man7.org, specifications.freedesktop.org) were read through their GitHub-hosted sources or mirrors: MicrosoftDocs/sdk-api, mkerrisk/man-pages, GNOME/libsecret.

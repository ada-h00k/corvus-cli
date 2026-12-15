# AGENTS.md

Instructions for AI coding agents (and a useful checklist for human contributors) working on corvus-cli.

corvus-cli is the Signal backend of [Corvus](https://github.com/ada-h00k/Corvus), a desktop multi-messenger. It is a single Rust executable built on [presage](https://github.com/whisperfish/presage) that implements the signal-cli command line and JSON-RPC interface Corvus expects. Corvus starts it as a separate process and talks to it over stdin/stdout. Read [README.md](README.md) first.

## Hard rules

1. **Reuse what exists.** Before writing anything new, search this repository, presage and libsignal-service for an existing implementation (helpers, conversions, RPC plumbing, store access, encryption primitives, test builders) and use or extend it. Do not add a second implementation of something that already exists, not even a slightly different one. If an existing piece almost fits, generalise it instead of copying it. Before adding a dependency, check whether the standard library or a crate already in `Cargo.toml` does the job.
2. **Rust only.** All code in this repository is Rust. Do not add C or C++ sources, build scripts that compile foreign code, or a second language for tooling. Native code reaches the program only through existing dependencies (libsignal, SQLCipher).
3. **Code comments are in English.** This covers source comments, doc comments, test names and descriptions, log and error messages, and developer docs.
4. **Commit messages must not name AI agents.** No `Co-Authored-By` trailers, no "Generated with …", no agent or vendor names in the author, committer or message. The `commit-msg` hook in `.githooks/` strips known attribution lines and refuses blocked identities, but it is a safety net, not a licence to add them. Activate it with `git config core.hooksPath .githooks` and never bypass it with `--no-verify`. Write commit messages in English, in the imperative mood, describing what changed and why.

## What this program is

- A drop-in replacement for the parts of signal-cli that Corvus uses: `--version`, `listAccounts`, `link` and `jsonRpc`, plus one-shot commands. The `--version` line ends with the signal-cli version whose interface is implemented (`COMPAT_VERSION` in `src/main.rs`). Corvus gates features on that last word, so keep it last.
- `stdout` of `jsonRpc` carries protocol lines only: one JSON object per line. Logs go to `stderr` through `tracing`. Never print anything else to `stdout`.
- The daemon runs on one thread because presage's store futures are `!Send`. Keep it that way: do not introduce `Send` bounds, `spawn` work that touches the store, or locks around store access.
- Corvus is the only intended client. The wire format is a contract with it (see below).

## Repository layout

| File | What it does |
|---|---|
| `src/main.rs` | Command line parsing, `--version`, `link`, `listAccounts`, start of the daemon |
| `src/daemon.rs` | The `jsonRpc` daemon: receive loop, `receive` notifications and every RPC method |
| `src/rpc.rs` | JSON-RPC framing, error codes, shared result helpers |
| `src/envelope.rs` | presage `Content` to signal-cli `receive` envelope JSON |
| `src/groups.rs`, `src/groupops.rs` | `listGroups` entries and the group commands (`updateGroup`, `quitGroup`, `joinGroup`) |
| `src/account.rs` | Block/unblock, message requests, `updateProfile`, `updateAccount` |
| `src/storage.rs` | Contact and group state in Signal's storage service (blocked, hidden, archived) |
| `src/identities.rs` | Safety numbers and trust decisions (`trust.json`) |
| `src/stickers.rs` | Sticker commands and sticker pack sync |
| `src/textstyle.rs` | `BodyRange` to signal-cli style strings (UTF-16 offsets) |
| `src/transfer.rs` | Import of the history archive offered by the phone while linking |
| `src/store.rs` | On-disk layout, opening the SQLCipher store, account index |
| `src/crypto.rs` | Encryption of data at rest (keyring, master key, frames) |
| `src/contract.rs` | Test-only generator of the JSON contract fixture |
| `tests/data/corvus-cli-contract.json` | The contract fixture shared with Corvus |

Put new code in the module that already owns the topic. Create a new module only for a genuinely new area, with a header comment that says what it does and which Corvus code reads its output.

## The contract with Corvus

Corvus parses what this program prints. A change to a method name, parameter, field name, field type or notification shape can break the GUI without any compile error.

- Do not rename, remove or retype existing fields. Add fields instead; Corvus ignores fields it does not know.
- Prefer the signal-cli shape for anything signal-cli already has. Deviations (such as `isContact` in `listContacts` and `isListed` in `listGroups`) must be additive and documented in `README.md`.
- After any change to emitted JSON, regenerate the fixture and copy it into the Corvus repository so its backend contract test checks the new output:

  ```sh
  CORVUS_UPDATE_CONTRACT=1 cargo test
  # then copy tests/data/corvus-cli-contract.json into Corvus (tests/data/)
  ```

- New RPC methods and notifications get an entry in `src/contract.rs` so the fixture covers them.
- Errors use the codes in `src/rpc.rs` (`failed`, `invalid`, `unsupported`). Return a clear message instead of panicking.
- A multi-messenger handshake (`describe` with a capability list) is planned in Corvus' `docs/MULTIMESSENGER.md`. When it is added, follow that document rather than inventing a different shape.

## Security and data at rest

- Everything in an account directory is encrypted when a secret is available: `keyring.enc`, `accounts.json.enc`, `trust.json.enc`, the SQLCipher store and the attachments. Corvus passes the secret in `CORVUS_CLI_SECRET`. Use the primitives in `src/crypto.rs`; do not write a second encryption scheme or add plaintext copies of data, even temporarily.
- Never log keys, secrets, message bodies, phone numbers, profile data or attachment contents. Tests must not contain real credentials or real phone numbers; use the fixed fake identities in the existing tests.
- Do not weaken the trust model: changed identity keys stay untrusted until verified, and sends to untrusted members are omitted.
- Do not change the on-disk layout or the encryption format without a migration that is atomic, versioned and tested against a fixture of the old format. An interrupted run must leave the old data intact.
- Treat everything that comes from the network or from the phone as untrusted input. Parse defensively, bound sizes, and sanitise file names before they touch the file system.

## Dependencies

- `presage` and `libsignal-service` come from the Corvus integration forks (`ada-h00k/presage`, branch `corvus`) and are pinned by `rev`. Never switch them to a moving branch. Keep `Cargo.lock` committed and build with `--locked`.
- Prefer changing the forks (and upstreaming where possible) over reimplementing library functionality here. For local work, use the uncommitted `[patch]` override described in `README.md`; do not commit path overrides.
- The libsignal backup crates are pinned to one tag (`v0.109.3`); keep them on the same version. `transfer.rs` documents the version boundary with presage's libsignal-service.
- CI runs `cargo audit`. Do not add a dependency that introduces a known advisory.
- Respect `rust-version` in `Cargo.toml`.

## Build and test

```sh
cargo build --release          # needs protoc, clang and cmake (libsignal's BoringSSL)
cargo test --locked
cargo fmt
cargo clippy --all-targets
```

- New behaviour needs a test in the module's `#[cfg(test)]` block. Build envelopes and fixtures with the existing helpers instead of writing new ones.
- Tests must be deterministic and offline. Do not contact Signal servers from tests.
- Keep `cargo fmt` and `cargo clippy` clean for the code you touch, and do not reformat unrelated code.

## Release and versioning

- The version lives in `Cargo.toml`; the `PKGBUILD` follows the version tag. Bump the version for user-visible or contract-relevant changes. Additive changes bump the minor version, fixes the patch version.
- Corvus checks releases by commit (`CORVUS_CLI_COMMIT` or `GITHUB_SHA` is embedded in `--version`). Do not change how the version line is built without updating Corvus' parser.
- Corvus pins and checksums the `corvus-cli` release it bundles (AppImage, Flatpak, Windows). A release must keep the asset names the Corvus workflows expect.

## Working style

- Keep changes focused. Do not mix refactors with behaviour changes.
- Update `README.md` when behaviour, environment variables or build requirements change. The environment variables in use are `CORVUS_CLI_DIR`, `CORVUS_CLI_SECRET`, `CORVUS_CLI_LOG`, `CORVUS_SWEEP_DAYS`, `CORVUS_CLI_COMMIT` and, for tests, `CORVUS_UPDATE_CONTRACT`.
- corvus-cli is licensed under AGPL-3.0. Do not add code or dependencies whose license is incompatible with it.

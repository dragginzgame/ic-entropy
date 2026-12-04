# IC Entropy agent instructions

Apply the installed [Toko Tooling baseline](TOKO-TOOLING.md) and its
[receipt](.toko-tooling.snapshot) for shared engineering and action authority.

## Ownership

- `crates/ic-entropy` is the sole product package. It owns IC acquisition and
  allocation-free generator and pool operations. Platform Runtime is required.
  Timers-driven refill, metrics and logging are optional.
- Hosts compose lifecycle and consumer admission. They own metrics storage and
  reporting, incarnation identity, and the log sink. Follow the
  [package API and lifecycle guide](crates/ic-entropy/README.md).
- Keep Canic, IcyDB and Auth out of the dependency graph. Use upstream
  cryptography and preserve applicable dependency notices. Keep test bodies and
  helpers in separate test modules.

## Checks

- Select `-p ic-entropy` and the affected feature combinations for focused
  checks. Use `CARGO_BUILD_WARNINGS=deny` for strict Clippy. The
  [Makefile](Makefile) defines the full test, lint, Wasm and Rustdoc matrices.
- `make check-rules` checks declarations and Rust source boundaries in both
  workspaces. `make fmt` and `make fmt-check` cover both roots.
- The [qualification workspace](qualification/README.md) installs the private
  probe on PocketIC using the local product crate. Its Wasm must share one
  compatible Platform Runtime executor and matching guard with Entropy and
  Timers. Read the manifests and locks for supplier selections.

## Tooling and releases

- Keep the exact Toko Tooling pin aligned in both manifests and lockfiles, and
  refresh its authenticated snapshot with `make toko-tooling-update`.
  `make install-tools install-hooks` prepares the selected tools and hooks.
- Use the [release workflow](docs/testing/release-validation.md) for authorized
  delivery. CI and the release adapters share `make validate-native`. Hosted
  CI supplies Apple Silicon coverage.
- The release adapter advances the product version in both lockfiles in one
  transaction. The private probe's version is independent.

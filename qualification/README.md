# Installed entropy qualification

This independent workspace builds an unpublished `entropy-probe` canister and
runs it on PocketIC. The probe uses the local `ic-entropy` crate with buffering,
metrics and logging enabled. It has a separate lockfile and private version.
The [release adapter](../scripts/release/adapter.sh) updates the product entry
in both lockfiles when releasing Entropy.

## Run from the repository root

Use the [pinned Rust toolchain](../rust-toolchain.toml), including its Wasm target.

```sh
cargo fetch --locked --manifest-path qualification/Cargo.toml
make install-qualification-tools
make qualification-check
make test-installed
```

The [Makefile](../Makefile) pins the `ic-testkit-server` CLI. Its setup command
makes one bounded download attempt, verifies the archive and executable, and
prepares the server in `.tools/pocket-ic-managed/`. Rerun setup after a transient
download failure. Each attempt retains reports under
`target/setup-pocket-ic/attempt.*/evidence/`.

`make qualification-tools-check` checks the prepared executable offline. The
installed test also checks it and starts the server locally. Cargo uses the
caller's network settings for locked dependency retrieval. Build outputs go
under `target/qualification/`. Both workspaces are covered by `make fmt-check`.

## Coverage

The [installed journey](entropy-probe/tests/installed.rs) exercises real IC
management randomness and timer dispatch in the simulator. It checks:

- Background refill to 256 seeds, idling at capacity, and refill after a draw.
- Bounded local draws, query refusal, and fresh requests independent of the
  buffered pool and generator budget.
- Dropped and stale requests, and refill recovery after genuine contention.
- Suspension and fresh reconstruction after stop/drain, upgrade/start, and
  reinstall.
- Host-owned metrics and logs across rebinding, reconstruction, and fresh
  installations.

The [probe endpoints](entropy-probe/src/lib.rs) use bounded Wire RPCs. The
native driver uses Testkit's PocketIC client with the same Wire codecs.
The contention fixture delays a simulator-controlled HTTP reply to hold the
fresh request open while the real timer attempts refill. Native model tests
cover the full retry budget. The installed journey awaits best-effort
instance deletion and checks that the server shuts down with no abandoned
owners or cleanup errors.

Linux PocketIC evidence applies to the simulated lifecycle above. Hosted
Apple Silicon, real subnets, downstream consumers, and arbitrary heap restore
require separate evidence. See the [validation guide](../docs/testing/release-validation.md)
for CI and release checks.

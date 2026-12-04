# Development, CI and release validation

The [Makefile](../../Makefile) owns the commands and feature matrix. The
[CI workflow](../../.github/workflows/ci.yml) owns host selection, timeouts,
artifact paths and cache keys. The [release adapter](../../scripts/release/adapter.sh)
connects the same checks to the installed Toko Tooling runner.

## Local checks

Use the [pinned Rust toolchain](../../rust-toolchain.toml). Select focused checks
as described in [AGENTS.md](../../AGENTS.md). Use `make test`, `make lint`,
`make check-wasm` and `make doc-check` for the full feature matrices.
Follow the [PocketIC guide](../../qualification/README.md) for installed
qualification.

`make check-rules` checks dependency pins and ownership in both workspaces,
lexical Candid and CBOR boundaries, and Rust type headers. Review macro-expanded
and semantic boundaries in the owning code. The probe's Wire endpoints are
private test contracts. Entropy has no public canister Wire API to baseline.

`make validate-native` runs product Clippy first, then product tests, Wasm and
Rustdoc, then qualification checks and the installed journey. Recursive Make
phases preserve those dependencies with parallel scheduling.

For workspace inventory, use `make deps-list` or
`make deps-list DEPENDENCY_MANIFEST=qualification/Cargo.toml`. Run the installed
[`toko-cloc` launcher](../../vendor/toko-tooling/scripts/dev/toko-cloc) from the
repository root. Select `--manifest qualification/Cargo.toml` for probe source
counts or `--docs .` for tracked Markdown counts.

## CI and diagnostics

Linux x86-64 and Apple Silicon run `make ci fmt-check`. The separate secrets
job scans history once. CI restores pinned tool downloads, checks the compiler,
fetches both locked graphs, and admits installed tools by receipt. Compiled
tools are cached separately from PocketIC setup.

On a CI failure, look at the setup, scanner-setup or validation artifact linked
from the job. The workflow selects the files and retention policy:

- [Compiler and fetch diagnostics](../../scripts/ci/setup-command.pl) retain
  phase status, compiler identities on success, and bounded, redacted excerpts.
  Tool logs and Testkit's setup reports are included in the setup artifact.
- [Scanner setup](../../scripts/ci/setup-scanner.sh) reports a bounded,
  redacted install log. Scanner findings and downloaded binaries are excluded
  from that artifact.
- Validation streams output to the job and retains it in `validation.log`.
  A diagnostic upload cannot turn a failed command into a pass.

Compilation cache restores check the inventory of files, modes and digests.
Cargo checks its own fingerprints afterward. An unusable cache drops only the
declared build outputs. Default-branch CI saves admitted build outputs after
validation. Release and publication evidence stay local to the checkout.

CI runs consumer fixtures with substituted inputs. For changes to the wiring,
use the matching fixture:

- Setup diagnostics: `bash scripts/ci/test-early-setup.sh` or
  `bash scripts/ci/test-scanner-setup.sh`.
- Version and lockfile updates: `make test-release-metadata`.
- Required cache and source inventory: `make test-required-inventory`.
- Gate ordering, dispatch and cache recovery: `make test-validation-dispatch`.

## Release and publication

Deploy delivers the current prepared version to GitHub first, then publishes
that same version of each selected crates.io-eligible package. Private packages
finish at GitHub. Start the next version when the next batch of work begins. The
numbered pending changelog entry selects the version before deployment; the
release command must produce exactly that number. For a Git-delivered tag with
publication outstanding, resume its publication at the existing version.

The release preflight prepares tools and PocketIC. When publishing separately
from a fresh checkout, first run `make install-tools install-qualification-tools`.

For a new delivery, select the release kind whose candidate matches the pending
changelog version. The release runner tags and pushes that version to GitHub.
Then publish the same version with `make publish`. If GitHub delivery completed
and only publication remains, verify the tag and registry state before publishing.

| Entrypoint | What it does |
| --- | --- |
| `make release-patch`, `make release-minor`, `make release-major` | Check source, pins, graph and formatting. Prepare both product lock entries together, then qualify the final-version commit before tagging and pushing. |
| `make publish` | Admit the final source and Cargo archive, run or reuse native validation, and verify the registry destination. |
| `make release-resume VERSION=X.Y.Z` | Recover a saved release attempt after identifying the failed phase. Preserve its evidence and use the saved source and destination. |

The product version advances in both locks. The private probe retains its own
version and runs against the local product source. Hosted CI owns macOS
execution. Local Linux evidence cannot establish it.

Release and publication share the [native stage](../../scripts/release/native-stage.sh).
On Linux it fetches with the caller's Cargo settings, then binds reusable
evidence to the exact source, locks, toolchain, dependency bytes, installed
tools and PocketIC executable. Unsupported hosts or build-environment overrides
run the ordinary gate. A missing or mismatched proof triggers execution.
Observation or custody failures stop admission. Publication still checks the
archive and registry when native validation is reused.

Under `target/release-validation/stages/attempts/`, `admission.json` records
execution or reuse and ties it to the original proof. Keep failed observations
and logs. Do not edit, transfer or restore these records as build-cache inputs.

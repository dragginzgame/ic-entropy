# IC Entropy

[`ic-entropy`](https://crates.io/crates/ic-entropy) gives Internet Computer
canisters fresh management randomness, bounded local byte generation, and
optional background buffering. Applications own their lifecycle and decide when
consumers may draw randomness.

## Get started

Add the crate to your canister package:

```sh
cargo add ic-entropy
```

From a replicated update, acquire a fresh 32-byte seed and expand it into a batch
with an explicit output budget:

```rust
async fn fresh_batch() -> Result<[u8; 64], ic_entropy::Error> {
    let seed = ic_entropy::fresh_seed().await?;
    let mut bytes = [0; 64];
    let mut generator = ic_entropy::Generator::from_seed(seed, bytes.len() as u64);
    generator
        .fill_bytes(&mut bytes)
        .expect("batch fits the new generator's budget");
    Ok(bytes)
}
```

`fresh_seed` makes one bounded-wait `raw_rand` request. When your protocol
requires fresh-after-commitment randomness, commit the decision before requesting
the seed. Expansion does not increase the seed's entropy.

Enable `buffered` for Timers-driven refill, `metrics` for host-shareable counters,
or `logging` for a host log sink. The
[package guide](crates/ic-entropy/README.md) covers these features, runtime
compatibility, lifecycle, and consumer-owned generators.

## Contributing

The [qualification guide](qualification/README.md) shows how to install PocketIC
and run the standalone canister tests. See
[development and release validation](docs/testing/release-validation.md) for
workspace checks and shared tooling. The [changelog](CHANGELOG.md) records
releases, including the [0.6 migration](CHANGELOG.md#060---2026-11-20).

## Source origin

The generator originated in IcyDB and uses the upstream ChaCha20
implementation from `rand_chacha`.
[Original source provenance](https://github.com/dragginzgame/ic-entropy/blob/39b6c8709c567c00e8108a2979cfcfe611259463/crates/ic-entropy/PROVENANCE.md)

See the [Toko Studios Network Licence](LICENSE.md) and
[contribution policy](CONTRIBUTING.md).

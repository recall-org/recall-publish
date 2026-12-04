# Recall Publish

This repository builds `recall-publish`, an official Recall extension.
The extension consumes the Recall CLI JSON/JSONL protocol.
Core owns the index, synchronization, imports, storage, and migrations.
Do not access `recall.db` or depend on Recall Rust internals.

## Development

Use standalone Cargo commands from this repository:

```sh
cargo audit --file Cargo.lock
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
cargo run --locked -- --recall-extension-manifest
cargo run --locked -- --help
```

Use cargo-audit 0.22.2.
Keep `Cargo.lock` in Git.
Keep the four embedded files under `python/` with `src/doctor.rs`.
Do not add code comments or documentation comments.
Keep machine output on stdout and diagnostics on stderr.
Use isolated data directories for runtime probes.
Do not publish a dataset without explicit authorization.

## Releases

Versions follow SemVer 2.0.0.
Use `-alpha.N`, `-beta.N`, or `-rc.N` for prereleases.
The release workflow accepts a `v<version>` tag that matches `Cargo.toml` and the extension manifest.
The workflow builds four platform archives and publishes their SHA-256 digests.
After publishing a stable release, run the `catalog-sync.yml` workflow in `recall-org/extensions` with `extension=publish` and the release `tag` to update the catalog.
Do not bump a version, create a tag, or publish a release without explicit authorization.
Keep the extension protocol and minimum Recall version compatible with supported callers.

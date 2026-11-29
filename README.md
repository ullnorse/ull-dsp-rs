# ull-dsp-rs

`no_std` signal processing for embedded sensors, under the `ull-*` naming
scheme. Crates here take plain sample data and return results; they do not
depend on `embedded-hal` or any driver. Device drivers live in
[ull-drivers-rs](https://github.com/ullnorse/ull-drivers-rs).

## Crates

- `ull-pulse-ox`: heart rate and SpO2 from PPG (photoplethysmography) samples, such as the red/IR output of a MAX30101.

## Local Checks

The repo pins Rust `1.85.0`.

```bash
cargo fmt --check --all
cargo clippy --locked --workspace --all-targets --all-features -- -D warnings
cargo test --locked --all-targets --all-features
```

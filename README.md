# ull-dsp-rs

`no_std` signal processing for embedded sensors. Crates here take plain sample
data and return results: no I/O, no `embedded-hal`, no driver or MCU
dependency. They run the same on a microcontroller and on a PC, so they can be
developed and tested against recorded data.

## Crates

| Crate | Input | Output | Status |
|---|---|---|---|
| [`ull-pulse-ox`](ull-pulse-ox) | red and IR PPG samples at a known rate | heart rate, SpO2 | skeleton |

## The `ull` Stack

`ull-dsp-rs` defines its own input types and never imports a driver crate, so one
algorithm serves every sensor that produces the same signal (MAX30101, MAX30102,
MAX86150, …); the app in a platform repo such as
[ull-esp-rs](https://github.com/ullnorse/ull-esp-rs) reads the driver and passes
plain samples in.

```text
write once ──► cargo sim (jumperwire.dev) ──► jumperwire test ──► cargo run (espflash) ──► ull-fleet-rs
```

| Layer | Project | Role |
|---|---|---|
| Drivers | [`ull-drivers-rs`](https://github.com/ullnorse/ull-drivers-rs) | 9 `no_std` `embedded-hal-async` 1.0 sensor & display crates on crates.io (`0.1`) |
| Signal DSP | **`ull-dsp-rs`** (this repo) | Pure `no_std` signal processing (zero HAL or driver dependencies) |
| ESP32 platform & BSPs | [`ull-esp-rs`](https://github.com/ullnorse/ull-esp-rs) | `ull-esp-core`, `ull-esp-platform`, and board crates (`c3-supermini`, `s3-devkitc`, `pocket`, `devkit-v1`) on crates.io (`0.1`); `cargo {c3,c6,s3}-sim` and `cargo {c3,c6,s3}-run` run the same ELF |
| Hardware & app logic | [`ull-pocket`](https://github.com/ullnorse/ull-pocket) | Open-hardware ESP32-C6 pocket environment meter (KiCad + `pocket-logic`/`pocket-ui`) |
| Fleet & OTA | [`ull-fleet-rs`](https://github.com/ullnorse/ull-fleet-rs) | Self-hosted fleet telemetry + Ed25519-signed OTA server & Leptos UI |
| Serial tool | [`rustcom`](https://github.com/ullnorse/rustcom) | Cross-platform graphical serial terminal |
| Simulator | [`jumperwire.dev`](https://jumperwire.dev) | Browser & CLI ESP32-C3/C6/S3 + analog circuit simulator (`cargo sim` & `jumperwire test`) |

## Layout

```text
ull-dsp-rs/
├── ull-<name>/       one crate per processing task
│   ├── src/lib.rs
│   └── README.md
└── Cargo.toml        workspace
```

## Using a crate

The crates are not on crates.io. Use a git or path dependency:

```toml
[dependencies]
ull-pulse-ox = { git = "https://github.com/ullnorse/ull-dsp-rs" }
```

## Checks

Rust is pinned to 1.85.0 (edition 2024) and `unsafe` code is forbidden
workspace-wide. CI runs the following, plus a `riscv32imac-unknown-none-elf`
build to keep every crate `no_std`:

```bash
cargo fmt --check --all
cargo clippy --locked --workspace --all-targets --all-features -- -D warnings
cargo test --locked --all-targets --all-features
```

## License

MIT

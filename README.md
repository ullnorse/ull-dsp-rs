# ull-dsp-rs

`no_std` signal processing for embedded sensors. Crates here take plain sample
data and return results: no I/O, no `embedded-hal`, no driver or MCU
dependency. They run the same on a microcontroller and on a PC, so they can be
developed and tested against recorded data.

## Crates

| Crate | Input | Output | Status |
|---|---|---|---|
| [`ull-pulse-ox`](ull-pulse-ox) | red and IR PPG samples at a known rate | heart rate, SpO2 | skeleton |

## Where this fits

```text
ull-esp-rs (or another platform repo)   platform → board → app
        │                    │
        ▼                    ▼
ull-drivers-rs          ull-dsp-rs
chip drivers,           signal processing,
embedded-hal only       no driver or HAL dependency
```

- **[ull-drivers-rs](https://github.com/ullnorse/ull-drivers-rs)** reads the
  chip, for example raw red/IR samples from `ull-max30101`.
- **ull-dsp-rs** turns samples into results. It defines its own input types
  and never imports a driver crate, so one algorithm serves every sensor that
  produces the same kind of signal (MAX30101, MAX30102, MAX86150, …).
- **The app** in a platform repo such as
  [ull-esp-rs](https://github.com/ullnorse/ull-esp-rs) connects the two:
  read the driver, convert its samples, pass them in.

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

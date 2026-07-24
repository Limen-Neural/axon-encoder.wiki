# Getting Started

## Installation

Add the crate from GitHub:

```toml
[dependencies]
axon-encoder = { git = "https://github.com/Limen-Neural/axon-encoder.git" }
```

With optional features:

```toml
[dependencies]
axon-encoder = { git = "https://github.com/Limen-Neural/axon-encoder.git", features = ["serde", "ndarray"] }
ndarray = "0.16"   # required if you construct ArrayView types yourself
```

For local development:

```toml
[dependencies]
axon-encoder = { path = "../axon-encoder" }
```

## Quick Start

```rust
use axon_encoder::prelude::*;

fn main() {
    let config = EncoderConfig::default();
    // Prefer try_new: rates in Hz, explicit dt_seconds (10 ms here).
    // RateEncoder::new(...) still works and defaults dt to 0.1 s.
    let mut encoder = RateEncoder::try_new(5.0, 100.0, (0.0, 1.0), 0.010)
        .expect("valid RateEncoder configuration");

    let input: Vec<f32> = (0..config.input_channels)
        .map(|i| i as f32 / (config.input_channels - 1) as f32)
        .collect();

    let output = encoder.encode(&input);
    println!("generated {} spikes", output.spikes.len());
}
```

### Rate encoder time semantics

`base_rate` / `max_rate` are physical rates in **hertz**. Batch encoding uses
Poisson per-bin probability `p = 1 - exp(-rate_hz * dt_seconds)`; streaming
accumulates `rate_hz * dt_seconds` into a fractional phase plus exact whole-spike
queue. Prefer `try_new(..., dt_seconds)`; `new` keeps `dt = 0.1` for migration.
Details: [Encoding Strategies](Encoding-Strategies).

### Fallible construction (`try_new`)

Most encoders expose **`try_new` → `Result<Self, EncoderError>`** (LIM-809 / PR #55)
for invalid rates, ranges, depths, or channel caps. Legacy `new` methods still
exist and may panic on the same invalid configs.

`PredictiveEncoder::new` returns `Result` (not panic) when `history_depth < 5` or
`num_channels` exceeds the `u16` channel-ID range. Serde deserialization applies
the same channel cap so untrusted saved state cannot bypass the constructor.

```rust
let mut encoder = PredictiveEncoder::new(5, vec![(2.0, 1)], 1)
    .expect("valid PredictiveEncoder");
```

## Architecture Overview

The crate is organized around a small set of reusable building blocks:

- `Encoder`: common trait for batch and streaming conversion from `&[f32]` to `EncodedOutput`
- `ModulatedEncoder`: object-safe neuromodulator path (PR #54); inherent wrappers also work without importing the trait
- `SpikeEvent`: one event with `channel`, `timestamp`, and `polarity`
- `EncodedOutput`: the standard return type for encoder implementations
- `EncoderConfig`: convenience configuration for input and output channel counts

The usual workflow is:

1. Choose an encoder based on what information matters most in your signal.
2. Initialize it with an input range or thresholds.
3. Call `encode()` for full-sample batches or `encode_step()` for streaming updates.
4. Feed the resulting spikes into a downstream SNN or event-processing layer.

## Examples

The repository ships runnable examples. Each should print a banner without panicking:

```bash
cargo run --example rate_encoding
cargo run --example delta_encoding
cargo run --example temporal_encoding
cargo run --example predictive_encoding
cargo run --example population_encoding
cargo run --example latency_encoding
cargo run --example ndarray_encoding --features ndarray
```

`PhaseEncoder` is available from the library API; there is no dedicated `phase_encoding` example binary yet.

**Local smoke (July 2026):** all six core examples plus `ndarray_encoding` passed with expected spike banners/behavior (re-verified around tip `8fff049` / PR #57).

## Feature Flags

| Feature | Description |
|---------|-------------|
| `serde` | Serialization/deserialization for core types and encoders |
| `ndarray` | `NdarrayEncoderExt` helpers for `ArrayView1` / `ArrayView2` (declare `ndarray` in your crate too) |
| `cuda` | Reserved empty feature (no backend implemented yet) |

### IDE / runner gotchas

- **Serde tests:** `tests/serde_tests.rs` is `cfg(feature = "serde")`. Without `--features serde` the harness has **0 tests** (“no test frames”). Use:
  ```bash
  cargo test --features serde --locked
  ```
- **Criterion benches:** `benches/encoders.rs` uses `harness = false`. IDE runners that inject libtest flags (`--format=json`, `-Z unstable-options`, `--show-output`) fail with “one of the values isn't valid for an argument”. Run from a terminal:
  ```bash
  cargo bench --bench encoders
  cargo bench --bench allocations
  ```

## Randomness

Rate, Population, and Poisson encoders sample unit floats in `[0, 1)` using
thread-local **`rand` 0.10.2** (`gen_unit_f32` / `gen_unit_f32_with_rng`).
Default runs are **not** reproducible across processes; use a seeded `StdRng`
with `gen_unit_f32_with_rng` for experiments. These helpers are **not** for
cryptographic secrets.

Full details and research references:
[Randomness and Reproducibility](Randomness-and-Reproducibility).

More verification tables: [Performance and Hardware](Performance-and-Hardware).

---

*Last updated: July 24, 2026*
*Updated by: Grok Build agent: Grok 4.5*
*Crate tip reference: `8fff049` (main, through PR #57)*

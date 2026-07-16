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
    let mut encoder = RateEncoder::new(5.0, 100.0, (0.0, 1.0));

    let input: Vec<f32> = (0..config.input_channels)
        .map(|i| i as f32 / (config.input_channels - 1) as f32)
        .collect();

    let output = encoder.encode(&input);
    println!("generated {} spikes", output.spikes.len());
}
```

## Architecture Overview

The crate is organized around a small set of reusable building blocks:

- `Encoder`: common trait for batch and streaming conversion from `&[f32]` to `EncodedOutput`
- `SpikeEvent`: one event with `channel`, `timestamp`, and `polarity`
- `EncodedOutput`: the standard return type for encoder implementations
- `EncoderConfig`: convenience configuration for input and output channel counts

The usual workflow is:

1. Choose an encoder based on what information matters most in your signal.
2. Initialize it with an input range or thresholds.
3. Call `encode()` for full-sample batches or `encode_step()` for streaming updates.
4. Feed the resulting spikes into a downstream SNN or event-processing layer.

## Examples

The repository ships runnable examples for the current encoder set:

```bash
# Basic encoders
cargo run --example rate_encoding
cargo run --example delta_encoding
cargo run --example temporal_encoding
cargo run --example predictive_encoding
cargo run --example population_encoding

# New in v0.4.0
cargo run --example latency_encoding
cargo run --example phase_encoding

# ndarray integration (requires ndarray feature)
cargo run --example ndarray_encoding --features ndarray
```

## Feature Flags

| Feature | Description |
|---------|-------------|
| `serde` | Serialization/deserialization for all encoder types |
| `ndarray` | ndarray array encoding via `NdarrayEncoderExt` |

## Randomness

Rate, Population, and Poisson encoders sample unit floats in `[0, 1)` using
thread-local **`rand` 0.10.2** (`gen_unit_f32` / `gen_unit_f32_with_rng`).
Default runs are **not** reproducible across processes; use a seeded `StdRng`
with `gen_unit_f32_with_rng` for experiments. These helpers are **not** for
cryptographic secrets.

Full details and research references:
[Randomness and Reproducibility](Randomness-and-Reproducibility).

---

*Last updated: July 16, 2026*
*Updated by: Grok Build agent: Grok 4.5*

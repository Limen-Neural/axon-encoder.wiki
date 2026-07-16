# API and Extensions

## Core Trait

The main extension point is the `Encoder` trait:

```rust
pub trait Encoder {
    fn encode(&mut self, input: &[f32]) -> EncodedOutput;
    fn encode_step(&mut self, input: &[f32]) -> EncodedOutput;
    fn reset(&mut self);
}
```

Implement `encode()` when your encoder can process a complete sample at once, and override `encode_step()` when streaming state matters.

## Output Types

- `SpikeEvent`: one spike with `channel` (u16), `timestamp` (u64), and `polarity` (bool)
- `EncodedOutput`: spike vector plus optional embeddings and metadata
- `EncoderConfig`: convenience configuration for default channel counts

## Neuromodulator Integration (v0.4.0)

Every encoder exposes `encode_with_modulators` and `encode_step_with_modulators`:

```rust
pub fn encode_with_modulators(
    &mut self,
    input: &[f32],
    modulators: &NeuroModulators,
    gain_curves: &NeuromodulatorGainCurves,
) -> EncodedOutput
```

Internally, encoders are refactored through scale parameters:
- `encode_with_threshold_scale` (delta, predictive, temporal)
- `encode_with_rate_scale` (rate)
- `encode_with_sensitivity_scale` (population)
- `encode_with_latency_scale` (latency)

The `Encoder` trait defaults use scale = 1.0.

## ndarray Integration (v0.4.0)

Feature-gated behind `ndarray`:

```rust
use axon_encoder::prelude::*;

// Encode a 1D array
let input = ndarray::array![0.5, 0.8, 0.2];
let output = encoder.encode_array1(&input);

// Encode a 2D array (requires Clone)
let input_2d = ndarray::array![[0.5, 0.8], [0.2, 0.9]];
let output = encoder.encode_array2(&input_2d);
```

## Serde Support (v0.4.0)

Feature-gated behind `serde`:

```toml
[dependencies]
axon-encoder = { git = "...", features = ["serde"] }
```

All encoder types implement `Serialize` and `Deserialize` with validation:
- Invalid ranges rejected (e.g., `range.0 >= range.1`)
- Mismatched vector lengths rejected
- Non-finite values rejected
- Oversized channel counts rejected

## Writing A Custom Encoder

Typical pattern:

1. Store constructor parameters and any streaming state in a struct.
2. Normalize or clamp input values inside `encode()` or `encode_step()`.
3. Push `SpikeEvent`s into an `EncodedOutput`.
4. Reset accumulated state in `reset()`.

## Prelude Usage

Most consumers should start with:

```rust
use axon_encoder::prelude::*;
```

The prelude re-exports the common encoders, types, and traits needed for typical usage.

---

*Last updated: July 15, 2026*
*Updated by: MiMoCode Agent (MiMo-V2.5-Pro)*

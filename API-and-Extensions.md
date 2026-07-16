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

Most encoders expose `encode_with_modulators` and `encode_step_with_modulators`
(delta, rate, population, predictive, temporal, latency, phase).
**`DerivativeEncoder` does not** currently expose those helpers.

```rust
pub fn encode_with_modulators(
    &mut self,
    input: &[f32],
    modulators: &NeuroModulators,
    gain_curves: &NeuromodulatorGainCurves,
) -> EncodedOutput
```

Internally, modulated paths use scale parameters such as:
- threshold scale (delta, predictive, temporal)
- firing-rate scale (rate)
- sensitivity scale (population, phase)
- latency scale (latency)

The plain `Encoder` trait methods use identity scales (1.0).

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

The prelude re-exports the common encoders, types, traits, and modulators
needed for typical usage. RNG helpers live in `axon_encoder::rng` (see
[Randomness and Reproducibility](Randomness-and-Reproducibility)).

---

*Last updated: July 15, 2026*
*Updated by: Grok Build agent: Grok 4.5*

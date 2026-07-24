# API and Extensions

## Core Traits

### `Encoder`

The main extension point:

```rust
pub trait Encoder {
    fn encode(&mut self, input: &[f32]) -> EncodedOutput;
    fn encode_step(&mut self, input: &[f32]) -> EncodedOutput;
    fn reset(&mut self);
}
```

Implement `encode()` when your encoder can process a complete sample at once, and override `encode_step()` when streaming state matters.

### `ModulatedEncoder` (PR #54)

Object-safe trait for neuromodulator-driven encoding (`&mut dyn ModulatedEncoder`):

```rust
pub trait ModulatedEncoder: Encoder {
    fn encode_with_gains(&mut self, input: &[f32], gains: EncodingGains) -> EncodedOutput;
    fn encode_step_with_gains(&mut self, input: &[f32], gains: EncodingGains) -> EncodedOutput;
    fn encode_with_modulators(
        &mut self,
        input: &[f32],
        modulators: &NeuroModulators,
        gain_curves: &NeuromodulatorGainCurves,
    ) -> EncodedOutput;
    fn encode_step_with_modulators(
        &mut self,
        input: &[f32],
        modulators: &NeuroModulators,
        gain_curves: &NeuromodulatorGainCurves,
    ) -> EncodedOutput;
}
```

Default methods evaluate gain curves then call `encode_with_gains` / `encode_step_with_gains`.
Implementors must sanitize gains (use public `EncodingGains::sanitize`).

**Inherent wrappers:** concrete encoders still expose `encode_with_modulators` /
`encode_step_with_modulators` so callers need not import the trait (UFCS-delegate
to `ModulatedEncoder`).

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

## Fallible constructors (PR #55 / LIM-809)

Prefer **`try_new` → `Result<Self, EncoderError>`** on public encoders. Legacy `new`
methods remain and typically panic on the same invalid configs.

| Type | Behavior |
|------|----------|
| `RateEncoder::try_new` | Four args: `base_rate`, `max_rate`, `range`, **`dt_seconds`** (finite, `> 0`); rates non-negative finite and ordered |
| `RateEncoder::new` | Three args; uses `DEFAULT_DT_SECONDS = 0.1`; panics only on invalid rates/range |
| `PredictiveEncoder::new` / `try_new` | `Result` — rejects `history_depth < 5` and oversized channel counts |
| Delta / Temporal / Population / Latency / Phase / Derivative | `try_new` for ranges, thresholds, channel caps |
| Serde (feature `serde`) | Re-validates constructors; Rate defaults missing `dt_seconds` to `0.1`; streaming state via `accumulators` (fractional phase) and optional `pending_spikes` |

### Rate / Poisson helpers

- `poisson::probability_from_rate_hz(rate_hz, dt_seconds)` → per-bin Poisson probability (`exp_m1` for tiny products)
- `PoissonEncoder::encode_rate_hz` / `encode_rate_hz_step` — rate path using that helper

## `ndarray` helpers (feature `ndarray`)

With the feature enabled, any `Encoder` gets `NdarrayEncoderExt`:

- `encode_array1` / `encode_step_array1` — `ArrayView1`
- `encode_array2` — independent rows (`&self`, requires `Clone`; clones per row)
- `encode_step_array2` — continuous stream across rows (`&mut self`)

Standard row-major layout is most efficient. Consumers should declare their own
`ndarray = "0.16"` dependency to construct views. Example:

```bash
cargo run --example ndarray_encoding --features ndarray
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
- Oversized channel counts rejected (including Predictive serde channel cap)

Run integration tests with:

```bash
cargo test --features serde --locked
```

Without the feature, `serde_tests` reports **0 tests** (expected).

## Writing A Custom Encoder

Typical pattern:

1. Store constructor parameters and any streaming state in a struct.
2. Normalize or clamp input values inside `encode()` or `encode_step()`.
3. Push `SpikeEvent`s into an `EncodedOutput`.
4. Reset accumulated state in `reset()`.
5. Optionally implement `ModulatedEncoder` and sanitize `EncodingGains` before applying scales.

## Prelude Usage

Most consumers should start with:

```rust
use axon_encoder::prelude::*;
```

The prelude re-exports the common encoders, types, traits (including `ModulatedEncoder`
when present), and modulators needed for typical usage. RNG helpers live in
`axon_encoder::rng` (see [Randomness and Reproducibility](Randomness-and-Reproducibility)).

---

*Last updated: July 24, 2026*
*Updated by: Grok Build agent: Grok 4.5*
*Crate tip reference: `8fff049` (main, through PR #57)*

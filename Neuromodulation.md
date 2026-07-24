# Neuromodulation

The neuromodulation system enables dynamic, biologically-inspired control of encoder behavior through gain curves and modulator levels.

## Core Concepts

### NeuroModulators

A state container holding the current levels of four neuromodulators:

```rust
pub struct NeuroModulators {
    pub dopamine: f32,
    pub cortisol: f32,
    pub acetylcholine: f32,
    pub tempo: f32,
}
```

Each modulator decays over time via `NeuroModulators::decay()`:

- Dopamine: 0.95x per step
- Cortisol: 0.90x per step
- Acetylcholine: 0.99x per step
- Tempo: 0.98x per step

Negative values are clamped to 0.0.

### GainCurve

Maps a modulator level to a gain multiplier:

```rust
pub struct GainCurve {
    pub input_range: (f32, f32),
    pub output_range: (f32, f32),
}
```

- Input values are clamped to `input_range`
- Output is linearly interpolated between `output_range.0` and `output_range.1`
- Non-finite inputs return identity gain (1.0)
- Invalid ranges return identity gain (1.0)

**Example:** A curve with `input_range: (0.0, 1.0)` and `output_range: (0.5, 2.0)` maps:

- Level 0.0 → gain 0.5
- Level 0.5 → gain 1.25
- Level 1.0 → gain 2.0

### ModulatorGainCurves

Assigns gain curves to specific encoding components:

```rust
pub struct ModulatorGainCurves {
    pub threshold: Option<GainCurve>,
    pub sensitivity: Option<GainCurve>,
    pub firing_rate: Option<GainCurve>,
    pub latency: Option<GainCurve>,
}
```

Each field is optional — `None` means no modulation for that component.

### NeuromodulatorGainCurves

Composes gain curves across all four modulators:

```rust
pub struct NeuromodulatorGainCurves {
    pub dopamine: ModulatorGainCurves,
    pub cortisol: ModulatorGainCurves,
    pub acetylcholine: ModulatorGainCurves,
    pub tempo: ModulatorGainCurves,
}
```

Gains compose multiplicatively: if dopamine sets `threshold_scale = 2.0` and cortisol sets it to `0.5`, the effective scale is `1.0`.

### EncodingGains

The output of gain curve evaluation — scales applied to encoder components:

```rust
pub struct EncodingGains {
    pub threshold_scale: f32,
    pub sensitivity_scale: f32,
    pub firing_rate_scale: f32,
    pub latency_scale: f32,
}
```

**`EncodingGains::sanitize` is public** so trait implementors can clamp non-finite and out-of-range scales before applying them.

**Zero-gain semantics:**

- `threshold_scale = 0.0` → every input spikes (maximum sensitivity)
- `sensitivity_scale = 0.0` → output suppressed (no spikes)
- `firing_rate_scale = 0.0` → firing rate is 0 (**full silence**)
- `latency_scale = 0.0` → all spikes at timestamp 0 (instant response)

For `RateEncoder` streaming, inactive / non-finite `firing_rate_scale` **clears**
fractional phase and any queued `pending_spikes` and emits **zero** spikes on that
step. It does **not** drain pre-silence backlog into the output (so a later
non-zero gain cannot burst old debt). Non-finite scales are sanitized to identity
(1.0) at the gains layer; a raw scale of `0.0` after sanitize remains silence.

## Usage Pattern

### Inherent methods (works without importing `ModulatedEncoder`)

Most encoders expose `encode_with_modulators` and `encode_step_with_modulators`
(delta, rate, population, predictive, temporal, latency, phase).
`DerivativeEncoder` does not currently expose those helpers:

```rust
use axon_encoder::prelude::*;

let mut encoder = DeltaEncoder::new(0.5, 256);
let modulators = NeuroModulators {
    dopamine: 0.8,
    cortisol: 0.2,
    ..Default::default()
};
let gain_curves = NeuromodulatorGainCurves {
    dopamine: ModulatorGainCurves {
        threshold: Some(GainCurve::new((0.0, 1.0), (0.5, 2.0))),
        ..Default::default()
    },
    ..Default::default()
};

let output = encoder.encode_with_modulators(&input, &modulators, &gain_curves);
```

### Trait object dispatch (`ModulatedEncoder`, PR #54)

```rust
fn encode_via_dyn(
    encoder: &mut dyn ModulatedEncoder,
    input: &[f32],
    modulators: &NeuroModulators,
    curves: &NeuromodulatorGainCurves,
) -> EncodedOutput {
    encoder.encode_with_modulators(input, modulators, curves)
}
```

Or call `encode_with_gains` after evaluating curves yourself (remember to sanitize).

## Example: Dopamine Modulation

Higher dopamine → lower threshold → more sensitive to changes:

```rust
let curves = NeuromodulatorGainCurves {
    dopamine: ModulatorGainCurves {
        threshold: Some(GainCurve::new((0.0, 1.0), (0.5, 0.1))),
        ..Default::default()
    },
    ..Default::default()
};

// High dopamine (0.9) → threshold_scale ≈ 0.14 (very sensitive)
let mods_high = NeuroModulators { dopamine: 0.9, ..Default::default() };

// Low dopamine (0.1) → threshold_scale ≈ 0.46 (less sensitive)
let mods_low = NeuroModulators { dopamine: 0.1, ..Default::default() };
```

## Implementation Notes

- Gain curves are evaluated per-encode call (not cached)
- `sanitize` / `sanitize_gain_scale` clamps values to `[0.0, 10000.0]` with NaN → 1.0
- Serde support: partial configs default omitted scales to 1.0
- f64 arithmetic used for span calculation to prevent overflow
- Integration tests cover dyn dispatch and non-finite gain sanitization (`tests/modulated_encoder_tests.rs`)

---

*Last updated: July 24, 2026*
*Updated by: Grok Build agent: Grok 4.5*
*Crate tip reference: `8fff049` (main, through PR #57)*

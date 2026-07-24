# Axon Encoder Wiki

`axon-encoder` is a Rust library for translating continuous values into spike-based representations for spiking neural networks.

**Version:** 0.4.0 | **Language:** Rust (Edition 2024) | **License:** MIT OR Apache-2.0

## What This Library Covers

- Deterministic and probabilistic sensory encoders
- Batch and streaming conversion paths through the `Encoder` trait
- Utility spike generators such as `PoissonEncoder`
- Core data types such as `SpikeEvent`, `EncodedOutput`, and `EncoderConfig`
- Neuromodulator-driven gain curves for dynamic encoding modulation
- Object-safe `ModulatedEncoder` trait on main (PR #54) plus inherent modulator methods
- Explicit rate/time semantics: `RateEncoder` `dt_seconds` and Poisson `encode_rate_hz` (PR #57)
- Fallible `try_new` constructors on main encoders (PR #55 / LIM-809)
- Optional `ndarray` view helpers (`NdarrayEncoderExt`, feature-gated)
- Serde support for serialization and deserialization (feature-gated)
- Thread-local `rand` sampling for stochastic encoders (see Randomness page)

## Start Here

- [Getting Started](Getting-Started)
- [Encoding Strategies](Encoding-Strategies)
- [Neuromodulation](Neuromodulation)
- [Randomness and Reproducibility](Randomness-and-Reproducibility)
- [API and Extensions](API-and-Extensions)
- [Performance and Hardware](Performance-and-Hardware)

## Available Surfaces On `main`

### Encoders

- `RateEncoder` — Analog → rate in **Hz** with explicit `dt_seconds` (batch Poisson `p`; streaming phase + pending queue; batch samples via `rand`)
- `DeltaEncoder` — Fires on absolute change exceeding threshold
- `TemporalEncoder` — Fires when recent behavior diverges from older behavior
- `PopulationEncoder` — Distributed representation via Gaussian tuning curves (samples via `rand`)
- `PredictiveEncoder` — Fires on prediction error (anomaly detection); causal warm-up; `new`/`try_new` return `Result`
- `DerivativeEncoder` — Produces positive/negative spikes on signed jumps
- `LatencyEncoder` — Encodes values as latency-coded spike times (v0.4.0)
- `PhaseEncoder` — Phase-locked spikes within oscillation cycles (v0.4.0)
- `PoissonEncoder` — Stochastic trains from probability **or** rate_hz × dt (samples via `rand`)

### Neuromodulation (v0.4.0)

- `NeuroModulators` — Dopamine, cortisol, acetylcholine, tempo levels
- `GainCurve` — Input-output mapping for modulator levels
- `ModulatorGainCurves` — Per-modulator gain curve configuration
- `NeuromodulatorGainCurves` — Composed gain curves for all modulators
- `EncodingGains` — Scales for threshold, sensitivity, firing rate, latency (`sanitize` is public for implementors)
- Inherent `encode_with_modulators` / `encode_step_with_modulators` on main encoders (not `DerivativeEncoder`)
- `ModulatedEncoder` — object-safe trait + dyn dispatch (PR #54, on main)

### Integration

- **`serde`** — Serialization for core types and encoders (feature-gated)
- **`ndarray`** — `NdarrayEncoderExt` for `ArrayView1` / `ArrayView2` helpers (feature-gated; consumers also declare `ndarray`)
- **`cuda`** — Empty feature flag reserved (no GPU backend on main)

## Local quality bar

Before calling a PR merge-ready, run the suite in [Performance and Hardware](Performance-and-Hardware#local-verification-reviewmd) (fmt, locked tests, serde feature matrix, clippy, examples, allocation/Criterion smokes). Verified through tip `8fff049` (PR #57): examples pass; allocations healthy; Criterion has no multi-x regressions (Rate batch path slightly heavier after f64 rate math / `exp_m1`; step path improved vs local baseline).

---

*Last updated: July 24, 2026*
*Updated by: Grok Build agent: Grok 4.5*
*Crate tip reference: `8fff049` (main, through PR #57)*

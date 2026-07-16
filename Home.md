# Axon Encoder Wiki

`axon-encoder` is a Rust library for translating continuous values into spike-based representations for spiking neural networks.

**Version:** 0.4.0 | **Language:** Rust (Edition 2024) | **License:** MIT OR Apache-2.0

## What This Library Covers

- Deterministic and probabilistic sensory encoders
- Batch and streaming conversion paths through the `Encoder` trait
- Utility spike generators such as `PoissonEncoder`
- Core data types such as `SpikeEvent`, `EncodedOutput`, and `EncoderConfig`
- Neuromodulator-driven gain curves for dynamic encoding modulation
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

- `RateEncoder` — Maps analog values to firing probability (batch path samples via `rand`)
- `DeltaEncoder` — Fires on absolute change exceeding threshold
- `TemporalEncoder` — Fires when recent behavior diverges from older behavior
- `PopulationEncoder` — Distributed representation via Gaussian tuning curves (samples via `rand`)
- `PredictiveEncoder` — Fires on prediction error (anomaly detection)
- `DerivativeEncoder` — Produces positive/negative spikes on signed jumps
- `LatencyEncoder` — Encodes values as latency-coded spike times (v0.4.0)
- `PhaseEncoder` — Phase-locked spikes within oscillation cycles (v0.4.0)
- `PoissonEncoder` — Stochastic spike train generation (samples via `rand`)

### Neuromodulation (v0.4.0)

- `NeuroModulators` — Dopamine, cortisol, acetylcholine, tempo levels
- `GainCurve` — Input-output mapping for modulator levels
- `ModulatorGainCurves` — Per-modulator gain curve configuration
- `NeuromodulatorGainCurves` — Composed gain curves for all modulators
- `EncodingGains` — Scales for threshold, sensitivity, firing rate, latency

### Integration

- Serde support — Serialization for core types and encoders (feature-gated `serde`)
- Empty `cuda` feature flag exists in `Cargo.toml` (reserved; no GPU backend on main)

---

*Last updated: July 15, 2026*
*Updated by: Grok Build agent: Grok 4.5*

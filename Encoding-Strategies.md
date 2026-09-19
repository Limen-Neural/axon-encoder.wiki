# Encoding Strategies

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

All public encoders implement `Encoder`. Prefer `try_new` where available.

| Encoder | Idea | Key params |
|---------|------|------------|
| **RateEncoder** | Intensity → rate (Hz) | `base_rate`, `max_rate`, range, **`dt_seconds`** |
| **DeltaEncoder** | Fire on absolute change | threshold, num_channels |
| **TemporalEncoder** | Recent vs older window diverge | window sizes / history |
| **PopulationEncoder** | Gaussian tuning across neurons | num_neurons, range, tuning_width |
| **PredictiveEncoder** | Fire on prediction error (causal warm-up) | history_depth, deviation thresholds |
| **DerivativeEncoder** | Signed jump → +/− spikes | per-channel thresholds |
| **LatencyEncoder** | Stronger → earlier spike time | max_latency, range |
| **PhaseEncoder** | Value → phase bin in cycle | cycle_steps, range |
| **PoissonEncoder** | Stochastic train from p or Hz×dt | steps; `encode_rate_hz(rate, dt)` |
| **EmbeddingRateEncoder** | Integrate-and-fire rate encoder over persistent per-channel membrane potentials (#81) | `num_channels`, `EmbeddingEncoderConfig { v_th }` |

## `EmbeddingRateEncoder` notes

Unified with the primary `Encoder` API in #81 (no separate state object):
`EmbeddingRateEncoder::try_new(num_channels, config)` + `encode` / `encode_step` /
`encode_into`. Per-channel membrane potentials persist across **every** call —
batch and streaming share one accumulate-and-fire path.

- One call is one tick: every spike lands at `TickOffset::ZERO`. The encoder
  reports *whether* a channel crossed threshold in the step, not *when* within
  it. Ticks are dimensionless — the config carries no `dt`.
- Soft reset: subtract the effective threshold after a spike, with a hard
  `0.0` fallback when the subtraction would be an `f32` no-op.
- Non-finite inputs are dropped rather than stored (a stored `NaN` would
  silence or pin a channel forever).
- Implements `ModulatedEncoder`: the sanitized `threshold_scale` maps onto the
  effective firing threshold (`> 1.0` raises `v_th` and reduces spiking;
  `0.0` makes every non-negative accumulation spike immediately).
- Serde-checkpointable: membrane potentials serialize, so a session can resume
  mid-stream (#86).

## Selection guide

| Data character | Start with |
|----------------|------------|
| Absolute intensity | Rate / Population |
| Sparse change events | Delta / Derivative |
| Sequences / trends | Temporal / Predictive |
| Timing codes | Latency / Phase |
| Explicit Poisson process | PoissonEncoder |

## Stochastic sampling

Rate, Population, and Poisson draw unit floats via `axon_encoder::rng` (thread-local by default). See [Randomness and Reproducibility](Randomness-and-Reproducibility).

## Examples

`cargo run --example rate_encoding` (also `delta_`, `latency_`, `population_`, `predictive_`, `temporal_`, `ndarray_encoding` with feature).

## Related

- [Getting Started](Getting-Started)
- [Neuromodulation](Neuromodulation)

---

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `0ba9ee3` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `0ba9ee3`*

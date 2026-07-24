# Encoding Strategies

This page summarizes the encoding models currently implemented on `main`.

## RateEncoder

Maps each analog value to a physical firing rate in **hertz** between `base_rate`
and `max_rate`, then applies an explicit sampling interval `dt_seconds`
(rate-style intensity coding; see neural coding overview in
[Randomness and Reproducibility](Randomness-and-Reproducibility)).

```text
rate_hz = base_rate + normalized * (max_rate - base_rate)

# batch (stochastic)
probability = 1 - exp(-rate_hz * dt_seconds)   # probability_from_rate_hz / exp_m1
spike if unit_float_from_rng() < probability

# streaming (deterministic)
phase += rate_hz * dt_seconds                  # fractional phase in [0, 1)
# emit whole spikes; keep remainder in pending_spikes (u64), ≤1024 emits/channel/step
```

- Prefer `RateEncoder::try_new(base_hz, max_hz, range, dt_seconds)` (finite, `dt > 0`).
- Compatibility: `RateEncoder::new(...)` uses `DEFAULT_DT_SECONDS = 0.1`, so unit-rate
  streaming still advances like the old deterministic `/ 10.0` increment.
- Batch `encode` samples via `crate::rng` / **`rand` 0.10.2**. Streaming does not sample.
- Non-finite sensor values are silent (0 Hz). Inactive neuromod
  `firing_rate_scale` clears phase + pending and emits nothing
  (see [Neuromodulation](Neuromodulation)).
- Extreme rates are capped at **1024 spikes per channel per streaming step**; leftover
  whole spikes stay in an exact `u64` queue (not lost to f32/f64 precision cliffs).

Use it when absolute input intensity should control firing density.

## DeltaEncoder

Fires when the absolute change from the last encoded value exceeds a threshold.

```text
delta = |current_value - last_value|
spike if delta > threshold
```

Use it for event-driven signals where changes matter more than steady state.

## TemporalEncoder

Tracks recent history per channel and fires when recent behavior diverges from older behavior.

```text
change = |mean(history[-3:]) - mean(history[-6:-3])|
spike if change > threshold
```

Use it for change detection, edge detection, or motion-like temporal events.

## PredictiveEncoder

Maintains an exponentially weighted expectation and fires on prediction error.

```text
threshold[i] = 0.9 * threshold[i] + 0.1 * mean(history[-5:])
deviation = |value - threshold[i]|
spike if deviation > threshold
```

Prediction errors are **causal**: history is updated so cold-start warm-up does not
emit a spurious anomaly burst on the first few samples (PR #56).

Use it for anomaly detection and adaptive baselines.

## PopulationEncoder

Represents one analog value through a population of neurons with Gaussian-like tuning curves.

```text
preferred_value[i] = range_min + (i / num_neurons) * (range_max - range_min)
distance = |input - preferred_value[i]|
rate = exp(-distance² / (2 * tuning_width²))
spike if unit_float_from_rng() < rate
```

Sampling uses the same `crate::rng` / **`rand`** path as rate encoding
(population / ensemble-style representation; see
[Randomness and Reproducibility](Randomness-and-Reproducibility)).

Use it when you want a distributed representation instead of a single-channel event.

## LatencyEncoder (v0.4.0)

Encodes analog values as latency-coded spike times. Stronger inputs fire earlier.

```text
normalized = clamp(value, range_min, range_max) / (range_max - range_min)
timestamp = (1.0 - normalized) * max_latency
```

- Values below range minimum → latest spike (weakest signal)
- Values above range maximum → timestamp 0 (strongest signal)
- NaN values → max_latency (weakest signal)

Use it when timing carries information about input strength.

## PhaseEncoder (v0.4.0)

Encodes analog values as phase-locked spikes within a repeating oscillation cycle.

```text
normalized = clamp(value, range_min, range_max) / (range_max - range_min)
phase_offset = floor(normalized * cycle_steps)
timestamp = current_phase + phase_offset
```

- Timestamps are monotonic within each call
- Cycle-relative phase is recoverable via `timestamp % cycle_steps`
- NaN inputs are skipped (no spike emitted)

Use it when you need oscillatory background timing for spike encoding.

## DerivativeEncoder

Produces positive or negative spikes when the signed jump exceeds a per-channel threshold.

Use it when polarity matters and you want to distinguish rises from drops.

## PoissonEncoder

Generates a spike train over a fixed number of time steps.

**Dimensionless path** (`encode` / `encode_step`):

```text
probability = clamp(input, 0.0, 1.0)
spike[i] = 1 if unit_float_from_rng() < probability else 0
```

**Rate path** (`encode_rate_hz` / `encode_rate_hz_step`):

```text
probability = probability_from_rate_hz(rate_hz, dt_seconds)
            = 1 - exp(-rate_hz * dt_seconds)   # via exp_m1 for tiny products
```

Draws use `crate::rng` / **`rand`** (see
[Randomness and Reproducibility](Randomness-and-Reproducibility)).
Unlike the other encoders, it does not implement `Encoder`; it returns `Vec<u8>` instead of `EncodedOutput`.

---

*Last updated: July 24, 2026*
*Updated by: Grok Build agent: Grok 4.5*
*Crate tip reference: `8fff049` (main, through PR #57)*

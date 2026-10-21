<!-- DeepWiki source=Limen-Neural/axon-encoder branch=main locale=en commit=0ba9ee36 generated_at=2026-09-19T01:12:16.393605 -->

# Encoder Implementations

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/encoders/mod.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/src/encoders/mod.rs)
- [src/encoders/property_support.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/src/encoders/property_support.rs)

</details>



This page provides an overview of the concrete encoder implementations available in `axon-encoder`. These encoders serve as the entry point for neuromorphic pipelines, converting continuous signal data into discrete `SpikeEvent` sequences `[src/types.rs:6-10]()`.

The library categorizes encoders by their underlying mathematical paradigm—ranging from simple rate-based magnitude mapping to complex predictive anomaly detection.

> [!NOTE]
> Since #112 (`be77ea8`, unreleased) there is also [`BaselineHoldTernaryEncoder`](3.8-BaselineHoldTernaryEncoder): signed `{-1, 0, +1}` events with a per-channel baseline that moves only on threshold crossings.

## Encoding Paradigms

The following diagram bridges the "Natural Language Space" of signal processing to the "Code Entity Space" of the `axon-encoder` implementation.

### Mapping Signal Concepts to Code Entities
```mermaid
graph TD
    subgraph "Signal Concepts"
        A["Magnitude"]
        B["Change/Delta"]
        C["Population Coding"]
        D["Temporal Patterns"]
        E["Anomaly/Prediction"]
        F["Vector Embeddings"]
    end

    subgraph "Code Entities (src/encoders/)"
        A1["RateEncoder"]
        B1["DeltaEncoder"]
        B2["DerivativeEncoder"]
        B3["BaselineHoldTernaryEncoder"]
        C1["PopulationEncoder"]
        D1["PhaseEncoder"]
        D2["LatencyEncoder"]
        D3["TemporalEncoder"]
        E1["PredictiveEncoder"]
        F1["EmbeddingRateEncoder"]
    end

    A --- A1
    B --- B1
    B --- B2
    B --- B3
    C --- C1
    D --- D1
    D --- D2
    D --- D3
    E --- E1
    F --- F1
```
**Sources:** `[src/encoders/mod.rs:1-20]()`, `[src/encoder.rs:72-76]()`

---

## Rate and Population Encoding

These encoders map the absolute magnitude or value of an input to spike activity.

### RateEncoder
The `RateEncoder` is the primary implementation for rate-coding, where the firing frequency of a neuron tracks the input magnitude `[src/encoders/rate.rs:3-9]()`. It supports two modes:
*   **Stochastic Batch:** Uses Poisson probability `p = 1 - exp(-rate * dt)` `[src/encoders/rate.rs:12-17]()`.
*   **Deterministic Streaming:** Uses a phase accumulator (`phases`) and a `pending_spikes` backlog to ensure precise firing rates over time `[src/encoders/rate.rs:19-24]()`, `[src/encoders/rate.rs:65-77]()`.

For details, see [RateEncoder](#3.1).

### PopulationEncoder
`PopulationEncoder` (0.6.0) gives **each input channel its own population** of units (spike channel `j * num_neurons + i`). The preferred grid covers both range endpoints, and the encoder panics if `input.len() * num_neurons > 65,536`. Each unit has a "preferred value" on a Gaussian tuning curve `[src/encoders/population.rs:3-8]()`. This is often used to represent coordinates or angles in a neural field.

For details, see [PopulationEncoder](#3.2).

### PoissonEncoder
Unlike other encoders, `PoissonEncoder` is a specialized stochastic generator that does not implement the standard `Encoder` trait. It is used for generating spikes based purely on a Poisson process using `probability_from_rate_hz` `[src/stochastic/poisson.rs:1-12]()`.

For details, see [PoissonEncoder and Stochastic Spike Generation](#3.6).

---

## Event-Based and Delta Encoding

These encoders focus on changes in the signal rather than the absolute magnitude, making them highly efficient for sparse data.

### DeltaEncoder
The `DeltaEncoder` emits a spike whenever the absolute difference between the current input and the `last_values` exceeds a `threshold` `[src/encoders/delta.rs:3-7]()`. It maintains internal state to track these deviations and supports polarity (positive/negative change) `[src/encoders/delta.rs:88-90]()`.

For details, see [DeltaEncoder](#3.3).

### DerivativeEncoder
`DerivativeEncoder` tracks the rate of change (velocity) of the signal, firing excitatory or inhibitory spikes based on the direction and magnitude of the signal's derivative `[src/encoders/derivative.rs:3-7]()`.

For details, see [Temporal Encoders: Phase, Latency, and Derivative](#3.4).

---

## Temporal and Predictive Encoding

These encoders utilize the time domain or historical context to generate spikes.

### Temporal Strategies
*   **PhaseEncoder:** Maps values to the phase of an internal oscillation cycle `[src/encoders/phase.rs:3-7]()`.
*   **LatencyEncoder:** Maps stronger inputs to earlier spikes (lower latency) within a fixed timing window `[src/encoders/latency.rs:3-7]()`.
*   **TemporalEncoder:** Detects patterns over time using dual-window moving averages to identify changes in signal "tempo" `[src/encoders/temporal.rs:3-8]()`.

For details, see [Temporal Encoders: Phase, Latency, and Derivative](#3.4).

### PredictiveEncoder
The `PredictiveEncoder` uses Exponentially Weighted Moving Averages (EWMA) to predict the next signal value. Spikes are generated when the "causal predictive error" (deviation from the mean) exceeds a threshold `[src/encoders/predictive.rs:3-9]()`.

For details, see [PredictiveEncoder and TemporalEncoder](#3.5).

---

## Machine Learning Integration

### EmbeddingRateEncoder
Located in `src/encoder.rs`, the `EmbeddingRateEncoder` is designed for integration with traditional machine learning embeddings. It does **not** normalize its input (removed in 0.5; callers normalize beforehand) and uses a membrane potential accumulation (`v_th`) mechanism with a soft-reset firing mechanism to convert embeddings into spikes `[src/encoder.rs:72-85]()`.

For details, see [EmbeddingRateEncoder](#3.7).

---

## Module Registry and Helpers

The `src/encoders/mod.rs` module serves as the central registry, re-exporting all public concrete encoder types and their companion functions `[src/encoders/mod.rs:13-20]`. Additionally, test modules such as `src/encoders/property_support.rs` provide scaffoldings like `sample_positive_finite`, `sample_gain_scale`, and `assert_unique_channel_spikes` to validate encoder invariants across randomized property suites `[src/encoders/property_support.rs:11-75]`.

**Sources:** `[src/encoders/mod.rs:1-20]()`, `[src/encoders/property_support.rs:1-75]()`

---

## Implementation Summary

The following table summarizes the primary role of each encoder type:

| Encoder | Logic Type | Primary Use Case |
| :--- | :--- | :--- |
| `RateEncoder` | Magnitude | General sensor magnitude to frequency mapping. |
| `DeltaEncoder` | Threshold | Efficient transmission of sparse, changing signals. |
| `PopulationEncoder` | Spatial | Representing coordinates or specific value ranges. |
| `LatencyEncoder` | Timing | Priority-based encoding (stronger = faster). |
| `PredictiveEncoder` | Anomaly | Detecting unexpected signal deviations (EWMA). |
| `EmbeddingRateEncoder`| ML/Vector | Converting static embeddings to spike rates. |

### Encoder Lifecycle and Traits
```mermaid
graph LR
    subgraph "Trait System"
        T1["Encoder Trait"]
        T2["ModulatedEncoder Trait"]
    end

    subgraph "Implementations (src/encoders/)"
        I1["RateEncoder"]
        I2["DeltaEncoder"]
        I3["PredictiveEncoder"]
        I4["...Others"]
    end

    subgraph "Output (src/types.rs)"
        O1["EncodedOutput"]
        O2["SpikeEvent"]
    end

    I1 -- "impl" --> T1
    I2 -- "impl" --> T1
    I3 -- "impl" --> T1
    I1 -- "impl" --> T2
    I2 -- "impl" --> T2
    
    T1 -- "returns" --> O1
    O1 -- "contains" --> O2
```
**Sources:** `[src/types.rs:21-27]()`, `[src/encoders/rate.rs:204-206]()`, `[src/encoders/delta.rs:146-148]()`

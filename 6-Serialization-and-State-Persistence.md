<!-- DeepWiki source=Limen-Neural/axon-encoder branch=main locale=en commit=0ba9ee36 generated_at=2026-09-19T01:12:16.393605 -->

# Serialization and State Persistence

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/Limen-Neural/axon-encoder/blob/main/README.md)
- [tests/serde_tests.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/tests/serde_tests.rs)

</details>



The `axon-encoder` library provides comprehensive support for persisting encoder configurations and internal states via the `serde` framework. This allows users to save the exact state of a neuromorphic encoding pipeline—including phase accumulators, moving averages, and membrane potentials—and restore them later to ensure temporal continuity in processing streams.

## Serde Feature and Supported Types

Serialization support is optional and controlled by the `serde` feature gate. When enabled, core data structures and encoder implementations derive `Serialize` and `Deserialize` traits [tests/serde_tests.rs:1-129]().

To enable serialization, add the following to `Cargo.toml`:

```toml
[dependencies]
axon-encoder = { version = "0.6", features = ["serde"] }
```

### Supported Types
The following categories of types support serialization:
*   **Core I/O**: `SpikeEvent`, `EncodedOutput` [tests/serde_tests.rs:6-26]().
*   **Encoders**: `RateEncoder`, `DeltaEncoder`, `PopulationEncoder`, `PredictiveEncoder`, `TemporalEncoder`, `LatencyEncoder`, `PhaseEncoder` [tests/serde_tests.rs:37-67](), [tests/serde_tests.rs:118-128]().
*   **State Management**: `EmbeddingEncoderConfig` [tests/serde_tests.rs:30-35]().
*   **Neuromodulation**: `GainCurve`, `ModulatorGainCurves`, `EncodingGains`, `NeuromodulatorGainCurves` [tests/serde_tests.rs:68-117]().

For details, see [Serde Feature and Supported Types](#6.1).

**Sources:** [README.md:27-32](), [tests/serde_tests.rs:1-129]()

## Implementation Detail: State Persistence

### Natural Language to Code Entity Mapping
The following diagram maps high-level persistence concepts to specific code entities within the library.

**Persistence Architecture Map**
```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Configuration Persistence"]
        B["State Continuity"]
        C["Modulation Rules"]
    end

    subgraph "Code Entity Space"
        A --> A1["EmbeddingEncoderConfig"]
        A --> A2["RateEncoder"]
        B --> B1["RateEncoder.phases"]
        B --> B2["PredictiveEncoder"]
        B --> B3["TemporalEncoder"]
        C --> C1["GainCurve"]
        C --> C2["NeuromodulatorGainCurves"]
    end

    style A1 stroke-dasharray: 5 5
    style B1 stroke-dasharray: 5 5
```
**Sources:** [tests/serde_tests.rs:30-128]()

## Legacy Migration and Custom Deserializers

To prevent invalid states from causing runtime panics and to support evolving internal representations, several encoders implement custom deserialization logic or validation checks.

1.  **Structural Integrity**: `PredictiveEncoder` and `TemporalEncoder` ensure that the lengths of internal history buffers match the number of configured thresholds [tests/serde_tests.rs:132-160]().
2.  **Parameter Bounds**: Deserialization fails if `history_depth` is below the architectural minimum [tests/serde_tests.rs:132-160]().
3.  **Legacy Format Migration**: The `RateEncoder` maintains compatibility with older checkpoints through specialized field renaming and deserialization handlers [README.md:41-48]().

### Deserialization Flow
```mermaid
sequenceDiagram
    participant U as User Code
    participant S as Serde (JSON/Bincode)
    participant E as Encoder Implementation
    participant V as Validation Utility

    U->>S: deserialize(data)
    S->>E: instantiate fields
    E->>V: validate_channel_count()
    V-->>E: Result
    E->>V: validate_non_negative_finite()
    V-->>E: Result
    alt is valid
        E-->>U: Ok(Encoder)
    else is invalid
        E-->>U: Err(EncoderError)
    end
```
For details, see [Legacy Migration and Custom Deserializers](#6.2).

**Sources:** [README.md:41-48](), [tests/serde_tests.rs:132-160]()

## Best Practices for Persistence

When persisting encoder state, consider the following technical constraints:

| Consideration | Recommendation | Code Reference |
| :--- | :--- | :--- |
| **Floating Point** | Use a format that preserves precision (e.g., Bincode or high-precision JSON) to avoid phase drift. | [README.md:43-48]() |
| **Determinism** | If using stochastic encoders (e.g., `PopulationEncoder`), note that RNG state is **not** serialized. | [README.md:56-60]() |
| **Temporal Gaps** | When restoring state after a large time gap, consider calling `reset()` to clear stale moving averages. | [README.md:43-48]() |
| **Feature Safety** | Always wrap serialization code in `#[cfg(feature = "serde")]` to ensure compatibility. | [tests/serde_tests.rs:1-1]() |

**Sources:** [README.md:43-60](), [tests/serde_tests.rs:1-1]()

<!-- DeepWiki source=Limen-Neural/axon-encoder branch=main locale=en commit=0ba9ee36 generated_at=2026-09-19T01:12:16.393605 -->

# Neuromodulation System

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/modulators.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/src/modulators.rs)

</details>



The Neuromodulation System in `axon-encoder` provides a biologically-inspired framework for dynamically adjusting encoder behavior. By simulating the effects of chemical signals like dopamine and cortisol, the system can scale firing rates, shift detection thresholds, or alter temporal sensitivity without requiring a heavy external runtime.

## Overview

Neuromodulation is implemented as a multiplicative gain system. Encoders that implement the `ModulatedEncoder` trait [src/lib.rs:124-158]() can accept `EncodingGains` [src/modulators.rs:196-202]() to modify their internal parameters (e.g., scaling the rate of a `RateEncoder` or the threshold of a `DeltaEncoder`).

The system is designed around three primary concepts:
1.  **Modulator Levels**: A set of scalar values representing current biological "state" (e.g., Dopamine level) in a `NeuroModulators` struct [src/modulators.rs:52-57]().
2.  **Gain Curves**: Piecewise-linear mappings (`GainCurve`) that translate a modulator level into a specific gain multiplier [src/modulators.rs:81-84]().
3.  **Encoding Gains**: The final set of sanitized multipliers (`EncodingGains`) applied to the encoding logic [src/modulators.rs:196-202]().

### Relationship to Core Traits

The `ModulatedEncoder` trait extends the base `Encoder` trait, adding methods to process inputs while applying these dynamic scales.

| Method | Purpose |
| :--- | :--- |
| `encode_with_gains` | Applies raw `EncodingGains` to the input [src/lib.rs:129-129](). |
| `encode_with_modulators` | Evaluates `NeuroModulators` against `NeuromodulatorGainCurves` to calculate gains before encoding [src/lib.rs:140-147](). |

Sources: [src/lib.rs:124-158](), [src/modulators.rs:1-10]()

---

## System Architecture

The following diagram illustrates how biological signals flow from raw modulator levels through gain curves to influence the final spike generation logic.

### Neuromodulation Signal Flow
```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Dopamine Level"]
        B["Cortisol Level"]
    end

    subgraph "Code Entity Space: src/modulators.rs"
        NM["NeuroModulators struct"]
        GC["GainCurve::evaluate()"]
        EG["EncodingGains struct"]
    end

    subgraph "Code Entity Space: src/lib.rs"
        ME["ModulatedEncoder trait"]
        EO["EncodedOutput"]
    end

    A -->|"f32 value"| NM
    B -->|"f32 value"| NM
    NM -->|"input to"| GC
    GC -->|"multiplicative scale"| EG
    EG -->|"passed to"| ME
    ME -->|"generates"| EO
```
Sources: [src/modulators.rs:52-57](), [src/modulators.rs:121-143](), [src/modulators.rs:196-202](), [src/lib.rs:124-158]()

---

## Key Components

### NeuroModulators and GainCurves
The system uses four primary modulator channels: **Dopamine**, **Cortisol**, **Acetylcholine**, and **Tempo** [src/modulators.rs:52-57](). Each channel can have an associated `GainCurve` [src/modulators.rs:81-84]() which defines how that specific chemical level influences encoder components like `firing_rate` or `threshold`. 

For details on the specific fields, decay constants (e.g., `EVENT_DOPAMINE_DECAY` [src/modulators.rs:12]()), and multiplicative composition, see [NeuroModulators and GainCurves](#4.1).

### Sibling-Crate Architecture
A core design principle of `axon-encoder` is its independence. It does not depend on an external neuromodulation runtime. Instead, it provides the structures and traits necessary for integration, while the actual "brain state" management often resides in a sibling crate or the user's application logic. This is bridged via an adapter pattern.

For details on the architectural boundaries and the adapter pattern, see [Sibling-Crate Architecture and Adapter Pattern](#4.2).

Sources: [src/modulators.rs:12-15](), [src/modulators.rs:52-84]()

---

## Data Transformation Mapping

This diagram maps the high-level structs to their roles in the transformation of analog signals to modulated spikes.

### Modulator to Gain Mapping
```mermaid
classDiagram
    class NeuroModulators {
        +f32 dopamine
        +f32 cortisol
        +f32 acetylcholine
        +f32 tempo
        +decay()
    }
    class NeuromodulatorGainCurves {
        +ModulatorGainCurves dopamine
        +ModulatorGainCurves cortisol
        +ModulatorGainCurves acetylcholine
        +ModulatorGainCurves tempo
        +evaluate(NeuroModulators) EncodingGains
    }
    class EncodingGains {
        +f32 threshold_scale
        +f32 sensitivity_scale
        +f32 firing_rate_scale
        +f32 latency_scale
    }
    
    NeuroModulators ..> NeuromodulatorGainCurves : input
    NeuromodulatorGainCurves --> EncodingGains : produces
```
Sources: [src/modulators.rs:52-66](), [src/modulators.rs:186-202]()

---

## Numerical Stability and Constraints

To ensure physical and numerical stability in SNN simulations, the system enforces several constraints on gains:
*   **Clamping**: All evaluated gains are sanitized to stay within the range `[0.0, 1e4]` using `MIN_GAIN_SCALE` and `MAX_GAIN_SCALE` [src/modulators.rs:18-27]().
*   **Finite Checks**: Non-finite values (NaN, Inf) are automatically mapped to identity (1.0) to prevent encoder crashes [src/modulators.rs:22-24]().
*   **Decay**: Modulator levels can be decayed over time using fixed constants (e.g., `CORTISOL_DECAY = 0.90`) to simulate biological reuptake [src/modulators.rs:13](), [src/modulators.rs:60-65]().

Sources: [src/modulators.rs:12-27](), [src/modulators.rs:60-65]()

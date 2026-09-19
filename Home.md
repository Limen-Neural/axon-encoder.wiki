# axon-encoder

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Flexible sensory encoding for spiking neural networks — continuous data → spike events.**

| | |
|--|--|
| **Version** | **0.4.0** (first crates.io release, experimental pre-1.0) |
| **Tip (main)** | [`0ba9ee3`](https://github.com/Limen-Neural/axon-encoder/commit/0ba9ee3) |
| **Tag** | [v0.4.0](https://github.com/Limen-Neural/axon-encoder/releases/tag/v0.4.0) |
| **crates.io** | https://crates.io/crates/axon-encoder |
| **docs.rs** | https://docs.rs/axon-encoder |
| **Edition / MSRV** | 2024 / **Rust 1.98.1** |
| **License** | MIT OR Apache-2.0 |
| **Image** | `ghcr.io/limen-neural/axon-encoder:0.4.0` |

Bridge between analog telemetry/sensor streams and event-driven SNN inputs. Deterministic and stochastic encoders, encoding-local gain curves, optional `ndarray` / `serde`. Not an SNN simulator, plasticity engine, or FPGA backend.

## Features

| Area | Capability |
|------|------------|
| Encoders | Rate, Delta, Temporal, Population, Predictive, Derivative, Latency, Phase, EmbeddingRate |
| Sinks | `SpikeSink` + `encode_into` / `encode_step_into` — allocation-reusing spike output |
| Time | Call-relative `TickOffset` timestamps, `Timebase`, `TimeCursor` (checked arithmetic) |
| Stochastic | Poisson + rate sampling via thread-local `rand` |
| Traits | `Encoder`, object-safe `ModulatedEncoder`, object-safe `SpikeSink` |
| Validation | Fallible `try_new` → `EncoderError` |
| Time | Explicit `dt_seconds` on rate / Poisson Hz paths |
| Features | `ndarray`, `serde` (no `cuda` feature in 0.4.0) |

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Dual sources (Cubic + Devin + package) + wiki map |
| [Release Notes](Release-Notes) | v0.4.0 publish (crates.io, GHCR, tag) |
| [Getting Started](Getting-Started) | Install, quick start, dt semantics |
| [Architecture](Architecture) | Owns / does not own |
| [Encoder Trait](Encoder-Trait) | `Encoder` + `ModulatedEncoder` |
| [Data Types](Data-Types) | SpikeEvent, EncodedOutput, config |
| [Encoding Strategies](Encoding-Strategies) | All encoders |
| [Neuromodulation](Neuromodulation) | Gains and modulators |
| [Randomness and Reproducibility](Randomness-and-Reproducibility) | RNG |
| [Error Handling](Error-Handling) | EncoderError |
| [API and Extensions](API-and-Extensions) | Features, custom encoders |
| [Examples](Examples) | Gallery |
| [Performance and Hardware](Performance-and-Hardware) | Benches, REVIEW gate |
| [CI and Quality](CI-and-Quality) | Workflows, Docker publish |
| [WASM](WASM) | WebAssembly notes |
| [Ecosystem](Ecosystem) | Sibling crates (no mutual deps) |
| [Glossary](Glossary) | Terms |

## Quick start

```toml
[dependencies]
axon-encoder = "0.4"
```

```rust
use axon_encoder::prelude::*;

let mut encoder = RateEncoder::try_new(5.0, 100.0, (0.0, 1.0), 0.010)
    .expect("valid RateEncoder");
let input: Vec<f32> = (0..256).map(|i| i as f32 / 255.0).collect();
let output = encoder.encode(&input);
```

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `0ba9ee3` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `0ba9ee3`*

## Devin DeepWiki mirror

Mirrored from **Devin DeepWiki** (generated 2026-09-19, commit `0ba9ee3`, branch `main`) by **Devin (Cognition)**.

- [1. Overview](deepwiki/1-Overview)
- [1.1. Getting Started](deepwiki/1.1-Getting-Started)
- [1.2. Architecture and Design Principles](deepwiki/1.2-Architecture-and-Design-Principles)
- [2. Core Traits and Data Types](deepwiki/2-Core-Traits-and-Data-Types)
- [2.1. Encoder and ModulatedEncoder Traits](deepwiki/2.1-Encoder-and-ModulatedEncoder-Traits)
- [2.2. Output Types: SpikeEvent and EncodedOutput](deepwiki/2.2-Output-Types-SpikeEvent-and-EncodedOutput)
- [2.3. Error Handling and Validation](deepwiki/2.3-Error-Handling-and-Validation)
- [2.4. Spike Time Model: TickOffset, Timebase, TimeModel](deepwiki/2.4-Spike-Time-Model-TickOffset-Timebase-TimeModel)
- [2.5. SpikeSink and Zero-Allocation Encoding](deepwiki/2.5-SpikeSink-and-Zero-Allocation-Encoding)
- [3. Encoder Implementations](deepwiki/3-Encoder-Implementations)
- [3.1. RateEncoder](deepwiki/3.1-RateEncoder)
- [3.2. PopulationEncoder](deepwiki/3.2-PopulationEncoder)
- [3.3. DeltaEncoder](deepwiki/3.3-DeltaEncoder)
- [3.4. Temporal Encoders: Phase, Latency, and Derivative](deepwiki/3.4-Temporal-Encoders-Phase-Latency-and-Derivative)
- [3.5. PredictiveEncoder and TemporalEncoder](deepwiki/3.5-PredictiveEncoder-and-TemporalEncoder)
- [3.6. PoissonEncoder and Stochastic Spike Generation](deepwiki/3.6-PoissonEncoder-and-Stochastic-Spike-Generation)
- [3.7. EmbeddingRateEncoder](deepwiki/3.7-EmbeddingRateEncoder)
- [4. Neuromodulation System](deepwiki/4-Neuromodulation-System)
- [4.1. NeuroModulators and GainCurves](deepwiki/4.1-NeuroModulators-and-GainCurves)
- [4.2. Sibling-Crate Architecture and Adapter Pattern](deepwiki/4.2-Sibling-Crate-Architecture-and-Adapter-Pattern)
- [5. ndarray Integration](deepwiki/5-ndarray-Integration)
- [5.1. NdarrayEncoderExt API Reference](deepwiki/5.1-NdarrayEncoderExt-API-Reference)
- [5.2. ndarray Usage Patterns and Examples](deepwiki/5.2-ndarray-Usage-Patterns-and-Examples)
- [6. Serialization and State Persistence](deepwiki/6-Serialization-and-State-Persistence)
- [6.1. Serde Feature and Supported Types](deepwiki/6.1-Serde-Feature-and-Supported-Types)
- [6.2. Legacy Migration and Custom Deserializers](deepwiki/6.2-Legacy-Migration-and-Custom-Deserializers)
- [7. RNG Subsystem](deepwiki/7-RNG-Subsystem)
- [7.1. RNG API and Thread-Local Generator](deepwiki/7.1-RNG-API-and-Thread-Local-Generator)
- [7.2. WASM Compatibility and Reproducible Experiments](deepwiki/7.2-WASM-Compatibility-and-Reproducible-Experiments)
- [8. Examples](deepwiki/8-Examples)
- [8.1. Encoder Examples Walkthrough](deepwiki/8.1-Encoder-Examples-Walkthrough)
- [8.2. Advanced Examples: Timebase, Sinks, ndarray, and Sibling Gains](deepwiki/8.2-Advanced-Examples-Timebase-Sinks-ndarray-and-Sibling-Gains)
- [9. Performance and Benchmarks](deepwiki/9-Performance-and-Benchmarks)
- [9.1. Throughput Benchmarks](deepwiki/9.1-Throughput-Benchmarks)
- [9.2. Allocation Benchmarks](deepwiki/9.2-Allocation-Benchmarks)
- [10. Infrastructure and CI](deepwiki/10-Infrastructure-and-CI)
- [10.1. CI Pipeline and MSRV Enforcement](deepwiki/10.1-CI-Pipeline-and-MSRV-Enforcement)
- [10.2. Docker and Dev Container](deepwiki/10.2-Docker-and-Dev-Container)
- [10.3. Code Quality, Coverage, and Review Gate](deepwiki/10.3-Code-Quality-Coverage-and-Review-Gate)
- [11. Testing and Validation](deepwiki/11-Testing-and-Validation)
- [11.1. Behavioral and Sink Tests](deepwiki/11.1-Behavioral-and-Sink-Tests)
- [11.2. Time Semantics, Public API, and Checkpoint Tests](deepwiki/11.2-Time-Semantics-Public-API-and-Checkpoint-Tests)
- [12. Glossary](deepwiki/12-Glossary)

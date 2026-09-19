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

> Mirrored from **Devin DeepWiki** (generated 2026-09-19, commit `0ba9ee36`, branch `main`) by **Devin (Cognition)** against `main` @ `0ba9ee3`.
> Source: [Devin wiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main)

## Start here

| Section | What's inside |
|---------|---------------|
| [1. Overview](1-Overview) | The library is designed to be unopinionated regarding the specific SNN simulator or hardware backend used, foc… |
| [2. Core Traits and Data Types](2-Core-Traits-and-Data-Types) | This page provides an overview of the foundational abstractions in axon-encoder. These traits, output types, t… |
| [3. Encoder Implementations](3-Encoder-Implementations) | This page provides an overview of the concrete encoder implementations available in axon-encoder. These encode… |
| [4. Neuromodulation System](4-Neuromodulation-System) | The Neuromodulation System in axon-encoder provides a biologically-inspired framework for dynamically adjustin… |
| [5. ndarray Integration](5-ndarray-Integration) | The axon-encoder crate provides optional integration with the ndarray ecosystem via the ndarray feature gate [… |
| [6. Serialization and State Persistence](6-Serialization-and-State-Persistence) | The axon-encoder library provides comprehensive support for persisting encoder configurations and internal sta… |
| [7. RNG Subsystem](7-RNG-Subsystem) | The axonencoder::rng module provides a centralized abstraction for random number generation used across stocha… |
| [8. Examples](8-Examples) | This page provides a high-level guide to all 11 example programs located in the examples/ directory of axon-en… |
| [9. Performance and Benchmarks](9-Performance-and-Benchmarks) | The axon-encoder library includes a comprehensive benchmarking suite designed to measure throughput and memory… |
| [10. Infrastructure and CI](10-Infrastructure-and-CI) | The axon-encoder project employs a rigorous CI/CD infrastructure designed to ensure cross-platform compatibili… |
| [11. Testing and Validation](11-Testing-and-Validation) | The axon-encoder integration test suite, housed within the tests/ directory, ensures functional correctness, z… |
| [12. Glossary](12-Glossary) | This glossary defines the core concepts, traits, and domain-specific terminology used throughout the axon-enco… |

<details>
<summary><b>Full index</b> — 43 pages</summary>

- [1. Overview](1-Overview)
- [1.1. Getting Started](1.1-Getting-Started)
- [1.2. Architecture and Design Principles](1.2-Architecture-and-Design-Principles)
- [2. Core Traits and Data Types](2-Core-Traits-and-Data-Types)
- [2.1. Encoder and ModulatedEncoder Traits](2.1-Encoder-and-ModulatedEncoder-Traits)
- [2.2. Output Types: SpikeEvent and EncodedOutput](2.2-Output-Types-SpikeEvent-and-EncodedOutput)
- [2.3. Error Handling and Validation](2.3-Error-Handling-and-Validation)
- [2.4. Spike Time Model: TickOffset, Timebase, TimeModel](2.4-Spike-Time-Model-TickOffset-Timebase-TimeModel)
- [2.5. SpikeSink and Zero-Allocation Encoding](2.5-SpikeSink-and-Zero-Allocation-Encoding)
- [3. Encoder Implementations](3-Encoder-Implementations)
- [3.1. RateEncoder](3.1-RateEncoder)
- [3.2. PopulationEncoder](3.2-PopulationEncoder)
- [3.3. DeltaEncoder](3.3-DeltaEncoder)
- [3.4. Temporal Encoders: Phase, Latency, and Derivative](3.4-Temporal-Encoders-Phase-Latency-and-Derivative)
- [3.5. PredictiveEncoder and TemporalEncoder](3.5-PredictiveEncoder-and-TemporalEncoder)
- [3.6. PoissonEncoder and Stochastic Spike Generation](3.6-PoissonEncoder-and-Stochastic-Spike-Generation)
- [3.7. EmbeddingRateEncoder](3.7-EmbeddingRateEncoder)
- [4. Neuromodulation System](4-Neuromodulation-System)
- [4.1. NeuroModulators and GainCurves](4.1-NeuroModulators-and-GainCurves)
- [4.2. Sibling-Crate Architecture and Adapter Pattern](4.2-Sibling-Crate-Architecture-and-Adapter-Pattern)
- [5. ndarray Integration](5-ndarray-Integration)
- [5.1. NdarrayEncoderExt API Reference](5.1-NdarrayEncoderExt-API-Reference)
- [5.2. ndarray Usage Patterns and Examples](5.2-ndarray-Usage-Patterns-and-Examples)
- [6. Serialization and State Persistence](6-Serialization-and-State-Persistence)
- [6.1. Serde Feature and Supported Types](6.1-Serde-Feature-and-Supported-Types)
- [6.2. Legacy Migration and Custom Deserializers](6.2-Legacy-Migration-and-Custom-Deserializers)
- [7. RNG Subsystem](7-RNG-Subsystem)
- [7.1. RNG API and Thread-Local Generator](7.1-RNG-API-and-Thread-Local-Generator)
- [7.2. WASM Compatibility and Reproducible Experiments](7.2-WASM-Compatibility-and-Reproducible-Experiments)
- [8. Examples](8-Examples)
- [8.1. Encoder Examples Walkthrough](8.1-Encoder-Examples-Walkthrough)
- [8.2. Advanced Examples: Timebase, Sinks, ndarray, and Sibling Gains](8.2-Advanced-Examples-Timebase-Sinks-ndarray-and-Sibling-Gains)
- [9. Performance and Benchmarks](9-Performance-and-Benchmarks)
- [9.1. Throughput Benchmarks](9.1-Throughput-Benchmarks)
- [9.2. Allocation Benchmarks](9.2-Allocation-Benchmarks)
- [10. Infrastructure and CI](10-Infrastructure-and-CI)
- [10.1. CI Pipeline and MSRV Enforcement](10.1-CI-Pipeline-and-MSRV-Enforcement)
- [10.2. Docker and Dev Container](10.2-Docker-and-Dev-Container)
- [10.3. Code Quality, Coverage, and Review Gate](10.3-Code-Quality-Coverage-and-Review-Gate)
- [11. Testing and Validation](11-Testing-and-Validation)
- [11.1. Behavioral and Sink Tests](11.1-Behavioral-and-Sink-Tests)
- [11.2. Time Semantics, Public API, and Checkpoint Tests](11.2-Time-Semantics-Public-API-and-Checkpoint-Tests)
- [12. Glossary](12-Glossary)

</details>

---

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `0ba9ee3` (main)*

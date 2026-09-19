<!-- DeepWiki source=Limen-Neural/axon-encoder branch=main locale=en commit=0ba9ee36 generated_at=2026-09-19T01:12:16.393605 -->

# RNG Subsystem

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitignore](.gitignore)
- [Cargo.lock](Cargo.lock)
- [src/rng.rs](src/rng.rs)

</details>



The `axon_encoder::rng` module provides a centralized abstraction for random number generation used across stochastic encoders [src/rng.rs:1-6](). It is designed to support both high-performance thread-local sampling and deterministic, seeded execution for reproducible scientific experiments [src/rng.rs:16-39]().

For details on API usage and performance optimizations like inlining, see [RNG API and Thread-Local Generator](#7.1). For WASM runtime considerations and reproducible experiment configurations, see [WASM Compatibility and Reproducible Experiments](#7.2).

Sources: [src/rng.rs:1-6]()

## Overview of Randomness Policy

The subsystem is built on the `rand` crate and utilizes OS entropy via `getrandom` or `sys_rng` [src/rng.rs:3-4](). It provides two primary helper functions for generating floating-point values in the unit interval `[0, 1)` [src/rng.rs:16-39]().

| Entity | Description | Usage Pattern |
| :--- | :--- | :--- |
| `gen_unit_f32` | Thread-local generator using `rand::rng()`. | One-off samples or simple interfaces [src/rng.rs:22-26](). |
| `gen_unit_f32_with_rng` | Generic function accepting any `R: Rng`. | Loops, batch processing, and seeded experiments [src/rng.rs:34-39](). |

Sources: [src/rng.rs:3-39]()

## RNG Data Flow and Architecture

**RNG Data Flow and Entity Mapping**

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Entropy Source"]
        B["Stochastic Decision"]
        C["Reproducible Seed"]
    end

    subgraph "Code Entity Space (src/rng.rs)"
        D["rand::rng()"]
        E["gen_unit_f32()"]
        F["gen_unit_f32_with_rng<R>(rng: &mut R)"]
    end

    subgraph "Consumer Space (src/poisson.rs)"
        G["PoissonEncoder::encode"]
        H["probability_from_rate_hz"]
    end

    A --> D
    D --> E
    E --> G
    C --> F
    F --> G
    B --> H
    H -- "threshold" --> G
```

Sources: [src/rng.rs:1-37](), [src/poisson.rs:87-116]()

## Child Pages Overview

- **[RNG API and Thread-Local Generator](#7.1)**: Covers `gen_unit_f32`, `gen_unit_f32_with_rng`, inlining for hot paths, and the `[WASM Compatibility and Reproducible Experiments](#7.2)**: Covers `wasm32-unknown-unknown` `getrandom` / `wasm-js` feature, CI wasm job, and seeded `StdRng` patterns for reproducible runs.

Sources: [src/rng.rs:1-12]()

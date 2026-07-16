# Performance and Hardware

## Runtime Model

`axon-encoder` focuses on CPU-side sensory encoding with lightweight dependencies and simple data paths.

Current goals on `main`:

- low overhead in core encoding loops
- support for both batch and streaming use cases
- small, composable encoder implementations

## Benchmarks

The repository includes Criterion benchmarks under `benches/encoders.rs` and allocation benchmarks under `benches/allocations.rs`.

Run them with:

```bash
cargo bench --bench encoders
cargo bench --bench allocations
```

### Latency Results (v0.4.0)

| Encoder | ns/channel | Assessment |
|---------|------------|------------|
| DeltaEncoder | 0.41 | At hardware limit (~1-2 CPU cycles) |
| PoissonEncoder | 1.9 | Excellent |
| RateEncoder | 2.4 | Good |
| TemporalEncoder | 3.7 | Good |
| PredictiveEncoder | 3.5 | Good |
| PopulationEncoder | 8.6 | Acceptable (exp() overhead) |

### Allocation Results

| Encoder | Allocs @256 | Bytes @256 |
|---------|-------------|------------|
| PoissonEncoder | 1 | 10 |
| DeltaEncoder | 7 | 4KB |
| PopulationEncoder | 7 | 4KB |
| RateEncoder | 10 | 32KB |
| TemporalEncoder | 7 | 4KB |
| PredictiveEncoder | 7 | 4KB |

## Static Analysis

The project uses Qodana for static analysis:

- CI integration via `.github/workflows/qodana_code_quality.yml`
- Rust linter: `jetbrains/qodana-rust:2026.1-eap`
- Results uploaded to Qodana Cloud

## Optimization Opportunities

Linear issues track optimization work:

| ID | Title | Priority |
|----|-------|----------|
| LIM-807 | Replace Global Atomic PRNG with Thread-Local RNG | **Done** (PR #50: `rand` 0.10.2 / `rand::rng()`) |
| LIM-808 | Pre-allocate EncodedOutput.spikes Vec | High |
| LIM-809 | Add Result-Returning Constructors | Medium |
| LIM-810 | Replace VecDeque with Circular Buffer | Medium |
| LIM-811 | Add Property-Based Testing | Medium |
| LIM-812 | Hoist u16::try_from Bounds Check | Low |
| LIM-813 | &mut EncodedOutput Output Parameter | Low |
| LIM-814 | Add SIMD Support | Low |
| LIM-815 | Fix EmbeddingRateEncoder Layout | Low |

## Hardware Scope

The crate is intentionally software-focused today.

- It does not include a GPU backend on `main`.
- It does not compile directly to FPGA or ASIC targets.
- It does not include device-specific runtime integration.

Downstream crates can consume the produced spike events and handle simulation, learning, or hardware deployment separately.

## Related Notes

- `PoissonEncoder` is useful for stochastic baseline trains and synthetic traffic generation.
- Streaming encoders such as `RateEncoder`, `TemporalEncoder`, and `PredictiveEncoder` keep internal state and should be benchmarked in both fresh and warmed conditions.
- After the PR #50 RNG swap, Criterion often reports **change within noise** for Rate / Population / Poisson; compare relative change %, not only absolute ns. Prefer `cargo bench` without libtest JSON flags (Criterion uses `harness = false`).
- Sampling details and research references: [Randomness and Reproducibility](Randomness-and-Reproducibility).

---

*Last updated: July 16, 2026*
*Updated by: Grok Build agent: Grok 4.5*

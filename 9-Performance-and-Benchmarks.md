<!-- DeepWiki source=Limen-Neural/axon-encoder branch=main locale=en commit=0ba9ee36 generated_at=2026-09-19T01:12:16.393605 -->

# Performance and Benchmarks

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [benches/allocations.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/benches/allocations.rs)
- [benches/encoders.rs](https://github.com/Limen-Neural/axon-encoder/blob/main/benches/encoders.rs)

</details>



The `axon-encoder` library includes a comprehensive benchmarking suite designed to measure throughput and memory allocation behavior across various encoding paradigms. These benchmarks ensure that the library meets its goals of high-performance streaming and zero-allocation steady-state operation.

> [!NOTE]
> **0.6.0 coverage (PR #103, LIM-1392; checked 2026-10-14 by Wiki Keeper (Grok Bot) at `bf5ded1`).** `encoders` now also covers `PhaseEncoder::{encode, encode_step, encode_into}`, `DerivativeEncoder::{encode, encode_step, encode_step_into}`, `EmbeddingRateEncoder::{encode, encode_step, encode_step_into}`, and `RateEncoder::encode_into`. `allocations` adds returning-path rows for every encoder plus Derivative, Phase, and EmbeddingRate rows. Neither suite benchmarks `StreamingEncoder`. Read `docs/BENCHMARKS.md` before comparing numbers. Different encoders do different work, so do not rank them by headline figures. Report spike counts next to allocation counts, and treat stochastic paths as distributions. PR #100 also made the one-spike-per-channel encoders (Delta, Derivative, Phase, EmbeddingRate) `reserve` sink capacity up front.

## Benchmark Suites

The project defines two primary benchmark targets in the codebase:
1.  **Throughput (`benches/encoders.rs`)**: Measures execution time and throughput using the `criterion` crate [benches/encoders.rs:6]().
2.  **Allocations (`benches/allocations.rs`)**: Tracks heap allocation counts and byte sizes using a custom global allocator [benches/allocations.rs:13]().

### Scale Parameters
Both suites use standardized scales to evaluate performance from small-scale sensor inputs to high-density neural populations:
*   `SCALES`: Evaluates encoders at 256, 1,000, and 10,000 channels [benches/encoders.rs:9](), [benches/allocations.rs:10]().
*   `POISSON_STEPS`: Specifically for the `PoissonEncoder`, evaluating the cost of simulating 10, 100, and 1,000 time steps [benches/encoders.rs:10](), [benches/allocations.rs:11]().

Sources: [benches/encoders.rs:9-10](), [benches/allocations.rs:10-11]()

---

## Throughput Benchmarks (encoders.rs)

The `encoders` benchmark utilizes `Criterion` to provide statistically significant timing data [benches/encoders.rs:6](). It tests both `encode` (batch/stateless) and `encode_step` (streaming/stateful) methods for all core encoders, including `RateEncoder`, `DeltaEncoder`, `PopulationEncoder`, `TemporalEncoder`, and `PredictiveEncoder` [benches/encoders.rs:1-4]().

For details on input generators (`normalized_input`, `shifted_input`, `temporal_level`) and how to interpret results for each encoder type, see [Throughput Benchmarks](#9.1).

### Implementation Details
To prevent compiler optimizations from skewing results, inputs and outputs are wrapped in `std::hint::black_box` [benches/encoders.rs:7](). For stateful encoders, the benchmarks cycle through input sequences to prevent the encoder from reaching a steady state with no spikes, which would artificially lower measured latency [benches/encoders.rs:128-144]().

### Throughput Data Flow
The following diagram illustrates how the benchmark harness interacts with the encoder entities.

**Benchmark Execution Flow**
```mermaid
graph TD
    subgraph "Criterion Harness"
        B_START["bench_rate_encoder"] --> B_ITER["b.iter()"]
        B_ITER --> BB_IN["black_box(input)"]
    end

    subgraph "Code Entity Space: Encoders"
        BB_IN --> RE_ENC["RateEncoder::encode"]
        BB_IN --> DE_ENC["DeltaEncoder::encode_step"]
        BB_IN --> PE_ENC["PopulationEncoder::encode"]
    end

    RE_ENC --> BB_OUT["black_box(output)"]
    DE_ENC --> BB_OUT
    PE_ENC --> BB_OUT
    BB_OUT --> B_ITER
```
Sources: [benches/encoders.rs:29-41](), [benches/encoders.rs:59-74](), [benches/encoders.rs:88-107]()

---

## Allocation Tracking (allocations.rs)

A core design goal of `axon-encoder` is to minimize or eliminate heap allocations during the "steady-state" execution of an encoding pipeline.

### The CountingAllocator
The `allocations` benchmark implements a `CountingAllocator` that wraps the `System` allocator [benches/allocations.rs:13-20](). It uses atomic counters to track:
*   `ALLOCATION_COUNT`: The number of allocation requests [benches/allocations.rs:16]().
*   `ALLOCATION_BYTES`: The total size of memory growth [benches/allocations.rs:17]().

Measurement is strictly scoped using `COUNTING_ENABLED`, an `AtomicBool` toggled via the `measure_operation` utility [benches/allocations.rs:15](), [benches/allocations.rs:88-101](). This ensures that setup phases (such as encoder creation and initial input vectors) are excluded from steady-state metrics.

For details on the zero-allocation steady-state goal and how memory reallocation is calculated, see [Allocation Benchmarks](#9.2).

**Allocation Measurement Architecture**
```mermaid
graph TD
    subgraph "Benchmark Utility"
        MO["measure_operation()"]
        PS["print_stats()"]
    end

    subgraph "Code Entity Space: Memory Management"
        GA["CountingAllocator: GlobalAlloc"]
        AE["ALLOCATION_COUNT: AtomicUsize"]
        AB["ALLOCATION_BYTES: AtomicUsize"]
        CE["COUNTING_ENABLED: AtomicBool"]
    end

    MO -- "1. Set True" --> CE
    MO -- "2. Execute" --> OP["Encoder::encode_step"]
    OP -- "alloc()" --> GA
    GA -- "If Enabled" --> AE
    GA -- "If Enabled" --> AB
    MO -- "3. Set False" --> CE
    MO -- "4. Collect" --> AE
    AE --> PS
```
Sources: [benches/allocations.rs:13-58](), [benches/allocations.rs:88-101]()

---

## Interpreting and Running Benchmarks

### Throughput
When running `cargo bench --bench encoders`, look for the time per iteration:
*   **Linear Scaling**: Encoders like `RateEncoder` and `DeltaEncoder` show linear time complexity relative to the `SCALES` parameter [benches/encoders.rs:9]().
*   **Stochastic Complexity**: `PopulationEncoder` performance scales with the number of neurons due to Gaussian tuning curve computations [benches/encoders.rs:59-74]().

### Allocations
When running `cargo bench --bench allocations`, output is structured as a CSV report [benches/allocations.rs:115-126]():
*   **Zero Allocations**: In steady-state operation (after initial warm-up), `allocations` and `bytes` columns should read `0`.
*   **Net Growth Focus**: The `dealloc` method is explicitly excluded from tracking to focus strictly on net growth metrics during measured operations [benches/allocations.rs:54-57]().

### Running Benchmarks
To execute the benchmark suites:

```bash
# Run throughput benchmarks
cargo bench --bench encoders

# Run allocation tracking (outputs CSV to stdout)
cargo bench --bench allocations
```

Sources: [benches/allocations.rs:54-57](), [benches/allocations.rs:115-126]()

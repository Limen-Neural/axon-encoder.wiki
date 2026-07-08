# Performance and Hardware

## Runtime Model

`axon-encoder` focuses on CPU-side sensory encoding with lightweight dependencies and simple data paths.

Current goals on `main`:

- low overhead in core encoding loops
- support for both batch and streaming use cases
- small, composable encoder implementations

## Benchmarks

The repository currently includes Criterion benchmarks under `benches/encoders.rs`.

Run them with:

```bash
cargo bench --bench encoders
```

These benchmarks are the current performance reference point on `main`.

## Hardware Scope

The crate is intentionally software-focused today.

- It does not include a GPU backend on `main`.
- It does not compile directly to FPGA or ASIC targets.
- It does not include device-specific runtime integration.

Downstream crates can consume the produced spike events and handle simulation, learning, or hardware deployment separately.

## Related Notes

- `PoissonEncoder` is useful for stochastic baseline trains and synthetic traffic generation.
- Streaming encoders such as `RateEncoder`, `TemporalEncoder`, and `PredictiveEncoder` keep internal state and should be benchmarked in both fresh and warmed conditions.

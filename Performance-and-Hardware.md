# Performance and Hardware

## Runtime Model

`axon-encoder` focuses on CPU-side sensory encoding with lightweight dependencies and simple data paths.

Current goals on `main`:

- low overhead in core encoding loops
- support for both batch and streaming use cases
- small, composable encoder implementations

## Local verification (REVIEW.md)

Human quality bar beyond GitHub Actions. Run before claiming a PR is ready when changing `src/`, public APIs, or randomness.

### Mandatory commands

```bash
cargo fmt --check
cargo test --locked
cargo test --features serde --locked
cargo clippy --all-features -- -D warnings
cargo test --package axon-encoder --lib -- rng::tests
```

### Recent local results (July 2026)

Host: local Linux (noisy). Tip context: through **`8fff049`** / PR #57 (Rate/Poisson
`dt_seconds`), after #52–#56 salvage and API solidify work.

| Check | Result |
|-------|--------|
| `cargo fmt --check` | pass |
| `cargo test --locked` | pass (incl. modulated integration tests) |
| `cargo test --features serde --locked` | pass (**9** serde tests) |
| `cargo clippy --all-features -- -D warnings` | pass |
| `rng::tests` + edge filters | pass |
| Examples (6 core + `ndarray_encoding`) | pass, no panics |
| Snyk Code / Aikido SAST / cargo-audit | clean on recent tips |

**Serde:** always pass `--features serde` or the integration harness has 0 tests.

## Benchmarks

The repository includes Criterion benchmarks under `benches/encoders.rs` and allocation benchmarks under `benches/allocations.rs`. Both use **`harness = false`**.

Run them with:

```bash
# Terminal only — not RustRover default "test" runner flags
cargo bench --bench encoders
cargo bench --bench allocations
# Optional filter:
cargo bench --bench encoders -- RateEncoder
```

**IDE note:** If the IDE injects `--format=json`, `-Z unstable-options`, or `--show-output`, Criterion fails with “one of the values isn't valid for an argument”. That is a **runner mismatch**, not a product regression.

### How to read Criterion

- Prefer **change %** over absolute ns (machine-dependent).
- Baseline is usually Criterion’s last local save — not a formal main-vs-PR A/B unless you used `--save-baseline` / `--baseline`.
- Low-single-digit % / “within noise” is usually fine.
- Real regressions are multi-x slowdowns or consistent multi-percent hits across scales.
- Full-suite Rate `encode_step` can look scary; re-run Rate-only to confirm noise.

### Latency Results (v0.4.0 reference)

| Encoder | ns/channel | Assessment |
|---------|------------|------------|
| DeltaEncoder | 0.41 | At hardware limit (~1-2 CPU cycles) |
| PoissonEncoder | 1.9 | Excellent |
| RateEncoder | 2.4 | Good |
| TemporalEncoder | 3.7 | Good |
| PredictiveEncoder | 3.5 | Good |
| PopulationEncoder | 8.6 | Acceptable (exp() overhead) |

### Allocation smoke (local, July 2026)

**Command:** `cargo bench --bench allocations`  
**Verdict:** Healthy — no surprise blow-ups post-#54/#57 (Rate step keeps dual phase + pending state).

| Encoder | @256 | @1k | @10k | Notes |
|---------|------|-----|------|--------|
| Poisson | 1 alloc / 10 B | 1 / 100 B | 1 / 1k B | Ideal |
| Delta / Temporal / Predictive (step) | 7 / 4 KB | 9 / 16 KB | 13 / 256 KB | Scales with buffers |
| Rate (step) | 10 / 32 KB | 12 / 128 KB | 15 / ~1 MB | Heavier path (phase + pending) |
| Population | 7–8 / ~2–8 KB | 9 / 16 KB | 12 / 128 KB | Fine |

### Criterion notes (local, post-#57 tip)

- No multi-x regressions that block merge for API-surface PRs.
- Population / Delta / Temporal / Predictive: flat or noise.
- Rate **batch** encode: modest local +% after f64 effective-rate / `exp_m1` (expected math cost; laptop noise).
- Rate **encode_step**: improved vs prior local baseline on the same host.
- Change % is vs Criterion’s last local baseline unless you used `--save-baseline` / `--baseline`.

## Static Analysis

The project uses Qodana for static analysis:

- CI integration via `.github/workflows/qodana_code_quality.yml`
- Rust linter: `jetbrains/qodana-rust:2026.1-eap`
- Results uploaded to Qodana Cloud

Codacy on recent PRs: **0 new issues**; complexity/duplication deltas for trait work are small and expected (inherent modulator wrappers are intentional API surface).

## Optimization Opportunities

Linear issues track optimization work:

| ID | Title | Priority |
|----|-------|----------|
| LIM-807 | Replace Global Atomic PRNG with Thread-Local RNG | **Done** (PR #50: `rand` 0.10.2 / `rand::rng()`) |
| LIM-809 | Result-Returning Constructors | **Done** on main encoders (`try_new`, PR #55); Predictive Result also #52 |
| LIM-808 | Pre-allocate EncodedOutput.spikes Vec | Throughput milestone |
| LIM-810 | Replace VecDeque with Circular Buffer | Throughput milestone |
| LIM-811 | Add Property-Based Testing | Medium |
| LIM-812 | Hoist u16::try_from Bounds Check | Low |
| LIM-813 | &mut EncodedOutput Output Parameter | Throughput milestone |
| LIM-814 | Add SIMD Support | Throughput milestone |
| LIM-815 | Fix EmbeddingRateEncoder Layout | Low |

## Hardware Scope

The crate is intentionally software-focused today.

- It does not include a GPU backend on `main` (`cuda` feature is reserved empty).
- It does not compile directly to FPGA or ASIC targets.
- It does not include device-specific runtime integration.

Downstream crates can consume the produced spike events and handle simulation, learning, or hardware deployment separately.

## Related Notes

- `PoissonEncoder` is useful for stochastic baseline trains and synthetic traffic generation.
- Streaming encoders such as `RateEncoder`, `TemporalEncoder`, and `PredictiveEncoder` keep internal state and should be benchmarked in both fresh and warmed conditions.
- After the PR #50 RNG swap, Criterion often reports **change within noise** for Rate / Population / Poisson; compare relative change %, not only absolute ns.
- Sampling details: [Randomness and Reproducibility](Randomness-and-Reproducibility).
- How to post results on PRs: see crate `REVIEW.md` (verdict first, tables, no IDE dumps).

---

*Last updated: July 24, 2026*
*Updated by: Grok Build agent: Grok 4.5*
*Crate tip reference: `8fff049` (main, through PR #57)*

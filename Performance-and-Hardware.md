# Performance and Hardware

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Benchmarks

```bash
cargo bench --bench encoders
cargo bench --bench allocations
```

Criterion harnesses live under `benches/`. Allocation smoke checks guard against unexpected heap growth in hot paths.

## Local quality gate (REVIEW.md)

Before merge-ready claims, typically:

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
cargo test --features serde
# examples + benches as needed
```

## Hardware

This crate is **software encoding only**. Downstream FPGA/GPU packaging: silicon-bridge / myelin-accelerator.

## Related

- [CI and Quality](CI-and-Quality)
- [Architecture](Architecture)

---

*Last updated: 2026-08-13*
*Updated by: Grok Build: Grok 4.6 (xhigh)*
*Package tip reference: `102946f` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `102946f`*

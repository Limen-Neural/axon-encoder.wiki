# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Install

**crates.io (recommended).** Cargo treats `"0.4"` as `^0.4` → `>= 0.4.0, < 0.5.0` (patch updates only). A `0.5` line is breaking; pin `"=0.4.0"` if you need an exact crate version.

```toml
[dependencies]
axon-encoder = "0.4"
```

Optional features: `ndarray` (view helpers), `serde` (serialize configs / gains). There is **no** `cuda` feature in 0.4.0.

```toml
[dependencies]
axon-encoder = { version = "0.4", features = ["ndarray"] }
ndarray = "0.16" # declare yourself so ArrayView types are in scope
```

**Git (bleeding edge):**

```toml
[dependencies]
axon-encoder = { git = "https://github.com/Limen-Neural/axon-encoder.git" }
```

Requires **Rust 1.97.1+** (edition 2024). See `rust-version` in the crate `Cargo.toml`.

```bash
cargo test --all-features
cargo run --example rate_encoding
```

## Rate encoder (preferred construction)

```rust
use axon_encoder::prelude::*;

// base_rate_hz, max_rate_hz, input range (min, max; values clamped), dt_seconds
let mut encoder = RateEncoder::try_new(5.0, 100.0, (0.0, 1.0), 0.010)?;
let output = encoder.encode(&[0.0, 0.25, 0.5, 0.75, 1.0]);
```

Range endpoints are inclusive after clamp: `0.0` maps to `base_rate`, `1.0` to `max_rate`.

### Time semantics

- `base_rate` / `max_rate` are **Hz**.
- Batch stochastic path: `p = 1 - exp(-rate_hz * dt_seconds)`.
- Streaming path accumulates expected spikes with `phase += rate_hz * dt_seconds`.
- Legacy `RateEncoder::new(base, max, range)` keeps **`dt_seconds = 0.1`** for migration.

### Poisson Hz helpers

```rust
use axon_encoder::poisson::PoissonEncoder;
let p = PoissonEncoder::new(100);
let train = p.encode_rate_hz(50.0, 0.001); // rate_hz, dt_seconds
```

## Prefer `try_new`

`new` may panic on invalid config; `try_new` returns `EncoderError` (rates, ranges, counts, windows, …).

## Next

- [Encoding Strategies](Encoding-Strategies)
- [Encoder Trait](Encoder-Trait)
- [Error Handling](Error-Handling)
- [Release Notes](Release-Notes)

---

*Last updated: 2026-08-13*
*Updated by: Grok Build: Grok 4.6 (xhigh)*
*Package tip reference: `102946f` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `102946f`*

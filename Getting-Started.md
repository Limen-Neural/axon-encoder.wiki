# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Install

```toml
[dependencies]
axon-encoder = { git = "https://github.com/Limen-Neural/axon-encoder.git" }
# features = ["ndarray", "serde"] as needed
```

```bash
cargo test --all-features
cargo run --example rate_encoding
```

## Rate encoder (preferred construction)

```rust
use axon_encoder::prelude::*;

// base_rate_hz, max_rate_hz, input range, dt_seconds
let mut encoder = RateEncoder::try_new(5.0, 100.0, (0.0, 1.0), 0.010)?;
let output = encoder.encode(&[0.0, 0.25, 0.5, 0.75, 1.0]);
```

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


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `2c13ba9` (main, v0.4.0)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home)*


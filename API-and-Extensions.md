# API and Extensions

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Features

| Feature | Effect |
|---------|--------|
| *(default empty)* | Core encoders + rand |
| `ndarray` | `NdarrayEncoderExt` for `ArrayView1` / `ArrayView2` |
| `serde` | Serialize core types / encoders |

There is **no** `cuda` feature in 0.4.0.

With `ndarray`, declare `ndarray` yourself so view types are in scope. Independent row encoding may require `Clone` on the encoder.

## Custom encoders

Implement `Encoder` (and optionally `ModulatedEncoder`). Sanitize gains before applying scales. See [Examples](Examples) and rustdoc for patterns.

## Prelude

```rust
use axon_encoder::prelude::*;
```

Re-exports traits, encoders, modulators, poisson, types, and (if enabled) ndarray ext.

## Related

- [Encoder Trait](Encoder-Trait)
- [Examples](Examples)
- [Release Notes](Release-Notes)

---

*Last updated: 2026-08-13*
*Updated by: Grok Build: Grok 4.6 (xhigh)*
*Package tip reference: `102946f` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `102946f`*

# API and Extensions

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Features

| Feature | Effect |
|---------|--------|
| *(default empty)* | Core encoders + rand |
| `ndarray` | `NdarrayEncoderExt` for `ArrayView1` / `ArrayView2` |
| `serde` | Serialize core types / encoders |
| `cuda` | Empty reserved flag (no GPU backend on main) |

With `ndarray`, declare `ndarray` yourself so view types are in scope. Independent row encoding may require `Clone` on the encoder.

## Custom encoders

Implement `Encoder` (and optionally `ModulatedEncoder`). Sanitize gains before applying scales. See cubic page *Creating Custom Encoders* for patterns.

## Prelude

```rust
use axon_encoder::prelude::*;
```

Re-exports traits, encoders, modulators, poisson, types, and (if enabled) ndarray ext.

## Related

- [Encoder Trait](Encoder-Trait)
- [Examples](Examples)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `2c13ba9` (main, v0.4.0)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home)*


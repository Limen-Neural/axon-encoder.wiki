# API and Extensions

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Features

| Feature | Effect |
|---------|--------|
| *(default empty)* | Core encoders + rand |
| `ndarray` | `NdarrayEncoderExt` for `ArrayView1` / `ArrayView2` |
| `serde` | Serialize core types / encoders |
| `wasm-js` | Selects getrandom's supported `wasm_js` backend for `wasm32-unknown-unknown` browser / Web Worker / Node.js 19+ targets (#91). Opt-in so non-JS, non-Web WASM consumers can select their own backend |

There is **no** `cuda` feature in 0.4.0.

With `ndarray`, declare `ndarray` yourself so view types are in scope. Independent row encoding may require `Clone` on the encoder.

`NdarrayEncoderExt` also exposes sink-writing helpers for allocation-reusing
paths (#89): `encode_array1_into` / `encode_step_array1_into` (with
`with_array1_input` borrow-preserving scratch for strided `ArrayView1`s) and
`encode_array2_into` / `encode_step_array2_into` (one sink per row).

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

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `0ba9ee3` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `0ba9ee3`*

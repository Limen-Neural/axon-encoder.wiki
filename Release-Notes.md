# Release Notes

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Grounded in package **main** @ `102946f` and tag **[v0.4.0](https://github.com/Limen-Neural/axon-encoder/releases/tag/v0.4.0)**.

| Pin | Value |
|-----|--------|
| crates.io / Cargo | `axon-encoder = "0.4"` (`^0.4` → `>= 0.4.0, < 0.5.0`) |
| MSRV | **1.97.1** |
| Edition | 2024 |
| License | MIT OR Apache-2.0 |
| docs.rs | https://docs.rs/axon-encoder |
| Tag / tip | `v0.4.0` = `102946f` |
| GHCR | `ghcr.io/limen-neural/axon-encoder:0.4.0` |

## [0.4.0] — 2026-08-13

First public packaging release. Published to [crates.io](https://crates.io/crates/axon-encoder).

### Packaging

- crates.io metadata: keywords, categories (`science`, `algorithms`, `simulation`), `documentation`, `readme`, lean `exclude`
- Empty `cuda = []` feature removed
- README: crates.io as primary install; crates.io-friendly (no sibling-repo sales pitch)

### CI / Docker

- Triple-OS native CI (Linux / macOS / Windows); MSRV pin must match Cargo, `rust-toolchain.toml`, workflow, Docker `FROM`
- Multi-stage image: builder runs tests; slim runtime ships example binaries
- **v\*** tags publish `:version` + `:latest` + `:SHA` to GHCR (Hub if credentials exist); main publishes `:SHA` only

### Earlier 0.4 track (already on main before the tag)

- Property tests (rate / population bounds)
- rustdoc examples
- Docker / Dev Container DX
- Sibling boundary docs + `sibling_gains_adapter` example
- Object-safe `ModulatedEncoder`, fallible `try_new`, explicit `dt_seconds`

### Links

- Release: https://github.com/Limen-Neural/axon-encoder/releases/tag/v0.4.0
- crates.io: https://crates.io/crates/axon-encoder
- Image: `docker pull ghcr.io/limen-neural/axon-encoder:0.4.0`

## Related

- [Getting Started](Getting-Started)
- [CI and Quality](CI-and-Quality)
- [Home](Home)

---

*Last updated: 2026-08-13*
*Updated by: Grok Build: Grok 4.6 (xhigh)*
*Package tip reference: `102946f` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `102946f`*

# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Workflows

| Workflow | Role |
|----------|------|
| `ci.yml` | fmt, clippy `--all-features`, tests, `cargo doc`; **Linux / macOS / Windows** |
| `coverage.yml` | Codecov |
| `qodana_code_quality.yml` | Qodana |
| `docker.yml` | PR: build/verify runtime + builder tests. **v\*** tags: publish GHCR (`:version`, `:latest`, `:SHA`). Main: `:SHA` only. Hub optional. |

Also: `.codacy.yml`, `qodana.yaml`, `REVIEW.md`.

## MSRV pin (1.97.1)

These must stay identical or CI fails:

- `Cargo.toml` `rust-version`
- `rust-toolchain.toml` `channel`
- `.github/workflows/ci.yml` toolchain pin
- `Dockerfile` / `.devcontainer/Dockerfile` `FROM rust:<ver>`

## Docker images

Published (after `v0.4.0` tag):

```bash
docker pull ghcr.io/limen-neural/axon-encoder:0.4.0
docker run --rm ghcr.io/limen-neural/axon-encoder:0.4.0
```

Local builder recheck: `docker build --target builder -t axon-encoder:builder . && docker run --rm axon-encoder:builder`

## Related

- [Performance and Hardware](Performance-and-Hardware)
- [Release Notes](Release-Notes)
- [Getting Started](Getting-Started)

---

*Last updated: 2026-08-13*
*Updated by: Grok Build: Grok 4.6 (xhigh)*
*Package tip reference: `102946f` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `102946f`*

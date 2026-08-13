# Overview

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Wiki map for **Limen-Neural/axon-encoder**, grounded in package **main** @ `102946f` (crate **0.4.0**; tag `v0.4.0`).

## Dual outline sources

| Source | URL / note |
|--------|------------|
| **Package (SoT)** | [README](https://github.com/Limen-Neural/axon-encoder/blob/main/README.md) · [docs.rs](https://docs.rs/axon-encoder) · [crates.io](https://crates.io/crates/axon-encoder) |
| **Devin DeepWiki** | https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main @ `102946f` (inspiration; 28 pages) |
| **Cubic** | https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home — **outdated** (last keyed to `2c13ba9` / pre-publish). Kept as **legacy topology** only. Do not merge Cubic PR #59. |

This GitHub wiki merges Cubic + Devin topologies with **package source of truth** after the first crates.io ship.

## One-line mission

Convert continuous sensory / telemetry values into spike events with pluggable strategies, optional encoding-local gains, and validated construction — not a full SNN simulator.

## Outline merge (best of both)

| Theme | Cubic (stale) | Devin (main @ 102946f) | GitHub page |
|-------|---------------|------------------------|-------------|
| Intro / install | Overview / quickstart | Overview, Getting Started | Home, Getting Started, **Release Notes** |
| Boundaries | Architecture | Architecture and Design Principles, Sibling-Crate Adapter | Architecture, Ecosystem |
| Traits / types / errors | Encoder trait, data types | Core Traits and Data Types | Encoder Trait, Data Types, Error Handling |
| Encoders | Core & advanced | Encoder Implementations (rate…Poisson, EmbeddingRate) | Encoding Strategies |
| Gains | Neuromodulation | Neuromodulation System | Neuromodulation |
| RNG | Stochastic / RNG | RNG Subsystem | Randomness and Reproducibility |
| ndarray / serde | Errors / features | ndarray Integration, Serialization | API and Extensions |
| Examples | Custom / examples | Examples | Examples |
| CI / Docker | Review / CI | Infrastructure, Docker, Quality | CI and Quality, Performance and Hardware |
| WASM | WASM | — | WASM |

## 0.4.0 snapshot

- First **crates.io** publish; install `axon-encoder = "0.4"` (`^0.4` → `< 0.5.0`)
- Empty `cuda` feature **removed**
- Triple-OS CI + MSRV **1.97.1** pin across Cargo / toolchain / Docker `FROM`
- GHCR image `ghcr.io/limen-neural/axon-encoder:0.4.0` on `v*` tags (`:SHA` on main)
- Sibling policy: no crate dependency either way; apps map state → `EncodingGains`
- Full detail: [Release Notes](Release-Notes)

## Page map

See [Home](Home) start table.

---

*Last updated: 2026-08-13*
*Updated by: Grok Build: Grok 4.6 (xhigh)*
*Package tip reference: `102946f` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `102946f`*

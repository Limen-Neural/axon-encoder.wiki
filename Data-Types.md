# Data Types

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Spike / output

| Type | Role |
|------|------|
| `SpikeEvent` | `channel` (u16), `timestamp: TickOffset`, `polarity` |
| `EncodedOutput` | `spikes: Vec<SpikeEvent>` + `embeddings: Option<Vec<f32>>`; no metadata field (#85) |
| `TickOffset` | Call-relative spike time: unsigned count of encoder ticks from the start of the emitting call. Never absolute, never wall-clock |
| `Timebase` | Physical duration of one tick, reported when the encoder is configured in physical units (e.g. `RateEncoder`'s `dt_seconds`) |
| `TimeModel` | How a call maps onto the caller's timeline (`Encoder::time_model`) |
| `TimeCursor` | Caller-owned absolute-time accounting: `absolute(offset)`, `advance()`, plus `checked_absolute`, `checked_advance`, `checked_absolute_nanos` — fail closed on `u64` saturation (#87) |

Time semantics (from `src/time.rs`): within one `EncodedOutput::spikes`
slice, spikes are channel-major (channel IDs non-decreasing), offsets
non-decreasing within a channel, and repeated same-offset bursts from one
channel are contiguous. Ticks are dimensionless by default.

## `EncodedOutput` metadata (#85)

The empty `EncodingMetadata` placeholder and its `metadata` field were removed
before 1.0. Configuration belongs to each concrete encoder's constructor —
there is no shared `EncoderConfig` object. Keep domain-specific telemetry in a
downstream adapter; `EncodedOutput` carries only events and an optional dense
embedding.

## Errors

See [Error Handling](Error-Handling) for the full `EncoderError` enum used by `try_new`.

## Serde

With `features = ["serde"]`, core types and many encoders serialize; see tests in `tests/serde_tests.rs`.

## Related

- [API and Extensions](API-and-Extensions)

---

*Last updated: 2026-09-18*
*Updated by: Devin (Cognition)*
*Package tip reference: `0ba9ee3` (main, v0.4.0 — crates.io + GHCR)*
*Cubic: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home) (outdated vs publish; topology only)*
*Devin DeepWiki: [axon-encoder](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/axon-encoder?branch=main) @ `0ba9ee3`*

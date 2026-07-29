# Data Types

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Spike / output

| Type | Role |
|------|------|
| `SpikeEvent` | `channel`, `timestamp`, `polarity` |
| `EncodedOutput` | Vector of spikes (+ optional metadata/embeddings surface) |
| `EncoderConfig` | Channel layout defaults (e.g. input channel count) |

## Errors

See [Error Handling](Error-Handling) for the full `EncoderError` enum used by `try_new`.

## Serde

With `features = ["serde"]`, core types and many encoders serialize; see tests in `tests/serde_tests.rs`.

## Related

- [API and Extensions](API-and-Extensions)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `2c13ba9` (main, v0.4.0)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home)*


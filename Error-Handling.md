# Error Handling

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Module:** `src/error.rs` — `EncoderError` (`#[non_exhaustive]`)

| Variant | Typical cause |
|---------|----------------|
| `NonFiniteRate` | NaN/inf rate |
| `RateOrder` | base_rate > max_rate |
| `InvalidRange` | non-finite or non-increasing range |
| `CountMustBePositive` | zero count |
| `NonPositiveOrNonFinite` | bad threshold / tuning width |
| `NonNegativeFinite` | bad non-negative param |
| `NumChannelsTooLarge` | exceeds u16 channel id |
| `HistoryDepthTooSmall` | temporal/predictive window |
| `StateLengthMismatch` | serde restore |
| `HistoryLengthExceedsDepth` | serde history |
| `WindowMustBePositive` | zero cycle/window |

Prefer `try_new` in libraries/apps; reserve panicking `new` for quick examples.

## Related

- [Getting Started](Getting-Started)
- [Data Types](Data-Types)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `2c13ba9` (main, v0.4.0)*
*Cubic wiki outline: [page-home](https://www.cubic.dev/wikis/Limen-Neural/axon-encoder?page=page-home)*


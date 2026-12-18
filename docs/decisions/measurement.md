# Measurement decisions

> 日本語版は [measurement.ja.md](measurement.ja.md) を参照してください.

The current rules about the loudness measurement that are this extension's own. How the measurement works is in `docs/design.md`. The weight the seed is given — the floor and the cap — is set for the shared meter, in channel-volume-core's [docs/decisions/measurement.md](https://github.com/semnil/channel-volume-core/blob/main/docs/decisions/measurement.md).

## The popup does not tell a seeded value from a measured one

- The popup shows the Integrated value the same way whether it still stands on the seed or on audio the meter has taken in since the page opened. Nothing on the popup says that the value shown is still the one from the previous session.
- The measurement is seeded from the stored LUFS, so the Integrated value is finite from the moment the seed goes in. On a channel that has a stored value, the Fallback badge — shown while Auto is on and no Integrated value has been obtained — therefore has practically no moment in which to appear.

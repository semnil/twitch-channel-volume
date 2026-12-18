# Suspended-context decisions

> 日本語版は [suspended-context.ja.md](suspended-context.ja.md) を参照してください.

The current rules about what the extension does while its `AudioContext` is suspended. How the extension brings the context back is in `docs/design.md`, "When the AudioContext is suspended". Both sections below are current limitations.

## The element is taken while the context is suspended

- `attach()` calls `createMediaElementSource` without looking at the context's state, while `attachAdElement()` refuses unless the state is `running`. The two paths decide the same operation differently.
- `attach()` takes the player's element whatever the context's state, also while it is suspended. `createMediaElementSource` can be called once per element, so the element is not available to another script after that.

## The display shows the gain while the context is suspended

- While the context is suspended, the popup and the gain overlay show a gain that is not yet in the audio path. `content.js` asks for `resume` on every `click` and `keydown` until the bridge reports `running`, and starts asking again when the context stops (`docs/design.md`, "When the AudioContext is suspended").

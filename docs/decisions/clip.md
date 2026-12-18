# Clip decisions

> 日本語版は [clip.ja.md](clip.ja.md) を参照してください.

The current rules about Twitch clips. How the extension treats a clip's media is in `docs/design.md`, "Media another origin serves" and "A clip is not volume-adjusted", and the stored clip fields are in `docs/development.md`, the note on the clip fields.

## A clip is left to the player

- A clip plays through the player's own audio path. The extension takes no clip element, keeps no gain, Auto setting or stored LUFS for a clip, and resolves no channel for it (`docs/design.md`, "Media another origin serves" and "A clip is not volume-adjusted").
- **A clip that is still silent**: `createMediaElementSource` can be called once per element, and an element that has been taken does not give its audio back to the player, so the extension leaving a clip alone says nothing about any other script on the page. Where a clip is silent with the extension loaded, the first thing to look for is a second copy of the extension on the same page: an older version from the store beside an unpacked one, or the script of a version that was reloaded without the page being reloaded (`page-bridge.js` runs in the MAIN world at `document_start`, so the old script stays in the page). In the page's Console, `[TCV] worklet module loaded` printed twice says two copies are running, and `[TCV] attached to video` on a clip page says one of them took the element; the extension does not print it for a clip's element.
- A silent element is checked first for media another origin serves: the source node of such an element outputs silence whatever the state of the `AudioContext`.

## Stored clip fields are deleted on the store's next write

- The next write of `channel-store.js` drops the clip fields a stored row carries, and deletes with them a row that held nothing else and the `clip-owner:<slug>` alias. What counts as a row holding no value is in `docs/development.md`, the note on the clip fields.

## The cross-origin refusal is logged at info, by its cause

- `content.js` logs `[TCV] player audio unavailable` at info where the cause is `cross-origin`, and at warn for every other cause.
- Chrome collects a content script's warnings as errors of the extension. `cross-origin` is the one cause that leaves the viewer nothing to do, so it is kept out of that list.
- The level follows the cause the bridge reports, not the kind of page: on an SPA navigation `content.js` sends `attach` before it resolves the channel and the kind of the new URL.

## A `data:` URL is read as cross-origin

- `mediaReach` in `page-bridge.js` reads an element whose media is a `data:` URL as served by another origin, so the element is left to the player.
- The code relies on Twitch giving a `<video>` no `data:` URL. Where one appears, the element is not taken and the player's audio stays as it is.

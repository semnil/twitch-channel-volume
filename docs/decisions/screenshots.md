# Screenshot decisions

> 日本語版は [screenshots.ja.md](screenshots.ja.md) を参照してください.

The current rules about the images under `docs/screenshots/` and the generator that draws them. What the generator does is in `docs/architecture.md`, "The screenshot generator and its output" (`gen_screenshots.py`, `docs/screenshots/`); `tools/fonts/` is in "File overview" of the same document.

## The screenshots are tracked

- The six images under `docs/screenshots/` — the popup, the settings page and the overlay, in English and in Japanese — are tracked. They are drawn with the typefaces the repository carries, moved into place only once the last of them is drawn, put back when a move stops part-way, and compared with what the code draws, pixel by pixel, in CI.

## Two generator tests fail without Pillow

- Where `python3` has no Pillow, the generator tests in `test.js` that carry `generatorSkip` skip themselves, and two tests that do not carry it fail: `a settings row too many is refused, not drawn off the sheet` and `an argument that is wrong is answered before the faces are needed`.
- A development machine installs the Pillow that CI installs (`pillow==12.2.0` in `.github/workflows/ci.yaml`); with it in place, `node test.js` skips no test.

# Error-list decisions

> 日本語版は [error-list.ja.md](error-list.ja.md) を参照してください.

The current rules about what reaches the list of errors Chrome keeps for the extension. The related rules are in `docs/design.md`, "A page fetch nothing handles", and in `docs/development.md`, "Diagnosing a failed action".

## The Worker wrapper carries no suppression

- The `Worker` wrapper in `page-bridge.js` adds nothing that keeps a failed `new Worker` out of the extension's error list. A constructor that throws through the wrapper throws to the page as it would without it.
- An error thrown through the wrapper carries a `page-bridge.js` line, so on a page that does not prevent the default of its own errors Chrome records it against the extension. twitch.tv prevents that default itself, which keeps the entry out of the list there.
- The fetch wrapper has an `unhandledrejection` listener beside it (`docs/design.md`, "A page fetch nothing handles"); the Worker wrapper has none.

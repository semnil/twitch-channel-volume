# Error-list decisions

> For the English version, see [error-list.md](error-list.md).

Chrome が拡張機能ごとに持つエラーの一覧に、何が載るかについての今の規則。関係する規則は、`docs/design.ja.md` の「だれも処理しないページの fetch」と、`docs/development.ja.md` の「失敗した操作を調べる」にある。

## The Worker wrapper carries no suppression

- `page-bridge.js` の `Worker` の包みには、失敗した `new Worker` を拡張機能のエラー一覧から外す処理を入れない。包みを通って例外を投げたコンストラクターは、包みが無いときと同じようにページへ例外を投げる。
- 包みを通って投げられたエラーは `page-bridge.js` の行を持つので、自分のエラーの既定の動作を止めないページでは、Chrome がそれを拡張機能のエラーとして記録する。twitch.tv はその既定の動作を自分で止めるので、そこでは一覧に載らない。
- fetch の包みの隣には `unhandledrejection` リスナーがある (`docs/design.ja.md` の「だれも処理しないページの fetch」)。Worker の包みには無い。

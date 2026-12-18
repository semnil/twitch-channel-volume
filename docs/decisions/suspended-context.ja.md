# Suspended-context decisions

> For the English version, see [suspended-context.md](suspended-context.md).

拡張機能の `AudioContext` が止まっている (suspended) 間の動きについての今の規則。AudioContext を動かし直す仕組みは `docs/design.ja.md` の「AudioContext が止まっているとき」にある。下の 2 つは、今ある制限。

## The element is taken while the context is suspended

- `attach()` は AudioContext の状態を見ずに `createMediaElementSource` を呼び、`attachAdElement()` は状態が `running` でなければ断る。同じ操作を 2 つの経路が別々に判断している。
- `attach()` は、AudioContext の状態によらず、止まっている間も、プレイヤーの要素を取る。`createMediaElementSource` は 1 つの要素につき 1 回しか呼べないので、その後、その要素はほかのスクリプトには取れない。

## The display shows the gain while the context is suspended

- AudioContext が止まっている間、popup とゲインのオーバーレイは、まだ音声の経路に入っていないゲインを表示する。`content.js` は、bridge が `running` を知らせるまで `click` と `keydown` のたびに `resume` を頼み、止まったらまた頼み始める (`docs/design.ja.md` の「AudioContext が止まっているとき」)。

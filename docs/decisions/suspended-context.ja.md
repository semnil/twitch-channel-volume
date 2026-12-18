# Suspended-context decisions

> For the English version, see [suspended-context.md](suspended-context.md).

拡張機能の `AudioContext` が止まっている (suspended) 間の動きについての今の規則。AudioContext を動かし直す仕組みは `docs/design.ja.md` の「AudioContext が止まっているとき」にある。下の 2 つは、今ある制限。

## The element is taken while the context is suspended

- `attach()` は AudioContext の状態を見ずに `createMediaElementSource` を呼び、`attachAdElement()` は状態が `running` でなければ断る。同じ操作を 2 つの経路が別々に判断している。
- `attach()` は、AudioContext がまだ止まっている間、視聴者の最初の操作より前に、プレイヤーの要素を取る。`createMediaElementSource` は 1 つの要素につき 1 回しか呼べないので、その後、その要素はほかのスクリプトには取れない。

## The display shows the gain while the context is suspended

- ページの読み込みから視聴者の最初の操作までの間、popup とゲインのオーバーレイは、まだ音声の経路に入っていないゲインを表示する。ページへの最初の `click` か `keydown` でこの時間は終わる。

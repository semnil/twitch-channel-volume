# Clip decisions

> For the English version, see [clip.md](clip.md).

Twitch のクリップについての今の規則。拡張機能がクリップのメディアをどう扱うかは、`docs/design.ja.md` の「別のオリジンが配るメディア」と「クリップは音量を調整しない」にあり、保存したクリップの項目は `docs/development.ja.md` のクリップの項目のメモにある。

## A clip is left to the player

- クリップは、プレイヤー自身の音声の経路で鳴らす。拡張機能はクリップの要素を取らず、クリップにはゲイン・Auto の設定・保存した LUFS を持たず、チャンネルも解決しない (`docs/design.ja.md` の「別のオリジンが配るメディア」と「クリップは音量を調整しない」)。
- **それでもクリップが無音のとき**: `createMediaElementSource` は 1 つの要素につき 1 回しか呼べず、取られた要素の音はプレイヤーへ戻らない。そのため、拡張機能がクリップを取らないことは、ページのほかのスクリプトについて何も保証しない。拡張機能を読み込んでいてクリップが無音なら、最初に、同じページで拡張機能の写しがもう 1 つ動いていないかを見る。ストアから入れた古い版が、手元から読み込んだ版と並んでいる場合と、拡張機能だけを読み込み直してページを読み込み直していない場合がある (`page-bridge.js` は MAIN world で `document_start` に動くので、古いスクリプトがページに残る)。ページのコンソールに `[TCV] worklet module loaded` が 2 回出ていれば写しが 2 つ動いていて、クリップのページに `[TCV] attached to video` が出ていれば、どちらかが要素を取っている。拡張機能は、クリップの要素についてこの行を出さない。
- 無音の要素は、最初に、別のオリジンが配るメディアを持っていないかを見る。そういう要素の source node は、`AudioContext` の状態にかかわらず無音を出す。

## Stored clip fields are deleted on the store's next write

- `channel-store.js` は次に書くときに、保存した行が持つクリップの項目を落とし、ほかに何も持たない行と `clip-owner:<slug>` の別名も一緒に消す。値を持たない行の決め方は `docs/development.ja.md` のクリップの項目のメモにある。

## The cross-origin refusal is logged at info, by its cause

- `content.js` は、`[TCV] player audio unavailable` を、原因が `cross-origin` のときは info で、ほかの原因のときは warn でログに出す。
- Chrome は content script の warn を拡張機能のエラーとして集める。`cross-origin` は、視聴者にできることが無いただ 1 つの原因なので、その一覧に載せない。
- ログの段階は、ページの種別ではなく、bridge が知らせる原因で決める。SPA 遷移では、`content.js` は新しい URL のチャンネルと種別を決める前に `attach` を送る。

## A `data:` URL is read as cross-origin

- `page-bridge.js` の `mediaReach` は、メディアが `data:` の URL の要素を、別のオリジンが配るものと読む。そのため、その要素はプレイヤーに任される。
- コードは、Twitch が `<video>` に `data:` の URL を渡さないことを前提にしている。渡されたときは、要素は取られず、プレイヤーの音はそのまま鳴る。

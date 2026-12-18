# Screenshot decisions

> For the English version, see [screenshots.md](screenshots.md).

`docs/screenshots/` の画像と、それを描く生成器についての今の規則。生成器のすることは `docs/architecture.ja.md` の「スクリーンショットの生成器とその出力」(`gen_screenshots.py`・`docs/screenshots/`) にある。`tools/fonts/` は `AGENTS.md` の「File overview」にある。

## The screenshots are tracked

- `docs/screenshots/` の 6 枚の画像 (popup・設定ページ・オーバーレイを、英語と日本語で 1 枚ずつ) を git で追跡する。リポジトリが持つ書体で描き、最後の 1 枚を描き終えてから置き換え、置き換えが途中で止まったら元に戻し、CI でコードが描くものと画素ごとに比べる。

## Two generator tests fail without Pillow

- `python3` に Pillow が無い環境では、`test.js` の生成器のテストのうち `generatorSkip` の付いたものは自分で skip し、付いていない 2 件 (`a settings row too many is refused, not drawn off the sheet` と `an argument that is wrong is answered before the faces are needed`) は失敗する。
- 開発機には、CI が入れるのと同じ Pillow (`.github/workflows/ci.yaml` の `pillow==12.2.0`) を入れる。入れた環境では、`node test.js` が skip するテストは無い。

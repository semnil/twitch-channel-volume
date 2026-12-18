# Packaging decisions

> For the English version, see [packaging.md](packaging.md).

作業用のディレクトリと、ストア用のパッケージに入れるものについての今の規則。詳しくは `docs/design.ja.md` の「予約済みの名前」と「パッケージは参照のつながりで選ぶ」にある。

## `work/` and `.claude/` are ignored at the root only

- `.gitignore` は、作業用の 2 つのディレクトリを `/work/` と `/.claude/` の形 (ルート直下だけ) で書く。`node test.js` は、`/work/` の行か `/.claude/` の行が無いとき、または先頭のスラッシュの無い `work/` か `.claude/` の行があるときに落ちる。

## The package is selected by reference graph

- `pack.py` は、manifest からたどれるものを zip に入れる (`docs/design.ja.md` の「パッケージは参照のつながりで選ぶ」)。

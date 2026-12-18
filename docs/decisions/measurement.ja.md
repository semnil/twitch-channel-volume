# Measurement decisions

> For the English version, see [measurement.md](measurement.md).

ラウドネスの計測についての今の規則のうち、この拡張機能だけに当たるもの。計測の仕組みは `docs/design.ja.md` にある。種 (計測の初めに入れておく保存値) に与える重み、つまり下限と上限は、共有のメーターについて決めてあり、channel-volume-core の [docs/decisions/measurement.ja.md](https://github.com/semnil/channel-volume-core/blob/main/docs/decisions/measurement.ja.md) にある。

## The popup does not tell a seeded value from a measured one

- popup は、Integrated の値がまだ種の上に立っているときも、ページを開いてからメーターに入った音の上に立っているときも、同じ形で表示する。「今出ている値は前回のセッションのもの」と伝える表示は置かない。
- 計測は保存済みの LUFS を種にして始まるので、Integrated は種を入れた時点から有限の数になる。そのため、保存値を持つチャンネルでは、Fallback のバッジ (Auto がオンで、Integrated がまだ得られていない間に出る) が出る時間が、事実上無い。

# MathHarvest · 数学手稿选集

**公开阅读版 0.1 · 2026-12-18**  
三篇 AI 辅助研究手稿，由 [stlin256](https://github.com/stlin256) 整理。这里提供 PDF 供阅读、核对和引用，不是经同行评议的期刊版本。没有对任何结果的首创性作保证。公开范围仅限下列文件，不含 TeX 源稿、证明工程、检验程序或内部记录。

| 手稿 | 读什么 | 核验范围 |
|---|---|---|
| [01 · Total domination, distance parity and the order of an extremal graph](manuscripts/01-sharp-order.pdf) | 从一个 18 点反例出发，研究 Graffiti.pc 第 302 题在指定超额下的最小阶数。 | 本版直接枚举复算该例：18 点、40 边，全支配数 7，最小偶距离点数 5，补图参数频数 1。原研究记录有一般结论的 Coq 检验；本次没有重跑该检验。 |
| [02 · Intersecting families, diameter-two domination and colour coverage](manuscripts/02-intersecting-families.pdf) | 用相交集族连接两个问题：直径二图的支配数，以及完全图里要选多少种颜色才能消除孤立点。 | 手写论证，无整篇形式验证。注意正文讨论的是最大值；没有声称解决按最小值理解的另一种表述。 |
| [03 · A computer-assisted four-powers stability bound](manuscripts/03-four-powers.pdf) | 对四幂和给出系数为 1/24 的稳定余项，用精确区间计算核验有界区域。 | 本次重放一维 21 盒、二维 351 盒（175 次细分），以及导数恒等式和尾部常数检查。整篇 1/24 结论未在 Coq 中形式化；没有主张系数最优。 |

每篇 PDF 的首页说明稿件来源、AI 参与和核验边界。前两篇保留 R6 时的内页及原页码，其中的 “private draft” 是历史版本标记；这三份带阅读版封面的 PDF 才是本次公开的文件。第三篇由 R10 正文重新排版。

**阅读路径：** 想先独立核对一个有限例子，可从第 01 篇最后一节的显式构造开始；想看计算机辅助证明的边界，可从第 03 篇的 Evidence status 开始。第 01 篇的原问题见 [Written on the Wall II](https://www.uhd.edu/academics/sciences/mathematics-statistics/wowii/)。

## 署名、引用和使用

见 [CITATION.md](CITATION.md)。`stlin256` 是此选集的整理者标识，不据此推定为所有数学结果的唯一作者。稿中所引问题和既有成果应依原文分别致谢或引用。

这是**公开阅读版**，没有为本文稿另行授予一般性的开放许可；依法可以使用的情形不受影响，第三方材料的权利不因列入参考文献而改变。请勿将“可在 GitHub 阅读”表述为“已采用开放源代码或 Creative Commons 许可证”。

---

**English.** Three AI-assisted, unrefereed mathematics manuscripts. See each cover for what was checked and what remains unverified. No general reuse licence is granted. The citation guide below identifies editions by manuscript, date and commit.

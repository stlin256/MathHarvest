![MathHarvest public reading edition. The cover depicts the 18-vertex graph in manuscript 01; the seven amber vertices form a clique.](assets/mathharvest-banner.svg)

**English · [简体中文](README_zh.md)**

# Reader’s guide

**Edition 0.2 · 19 December 2026 · Curated by [stlin256](https://github.com/stlin256)**

MathHarvest collects four AI-assisted research manuscripts in graph theory, extremal combinatorics, inequalities and authenticated data structures. Each PDF starts with a cover note explaining what was checked and what still rests on a written argument. The papers have not been peer reviewed. No claim of priority is made.

## The manuscripts

### 01 · [Total domination, distance parity and the order of an extremal graph](manuscripts/01-sharp-order.pdf)

**Graph theory · 6 pages.** How small can a counterexample to [Graffiti.pc conjecture 302](https://www.uhd.edu/academics/sciences/mathematics-statistics/wowii/) be? Section 4 constructs an 18-vertex graph with 40 edges: its total domination number is **7**, while the two quantities on the other side of the proposed bound sum to **5 + 1**. This is the graph in the banner, with the seven vertices of its clique highlighted.

![A narrow amber seam splits a dark slab of slate.](assets/illustrations/01-counterexample.webp)

*Counterexample. A single exception breaks an otherwise uniform rule.*

The original reading edition checked those values by direct enumeration. For a positive integer excess $t$, the minimum order is $5t+13$. The R11 check also covers the fixed-order statement. For every $n\ge 18$, the largest possible excess is $\lfloor(n-13)/5\rfloor$.

### 02 · [Intersecting families, diameter-two domination and colour coverage](manuscripts/02-intersecting-families.pdf)

**Extremal combinatorics · 15 pages.** In a diameter-two graph, any two closed neighbourhoods meet. In an edge-coloured complete graph, the sets of colours incident to any two vertices also meet. Sections 1 and 6 use this connection to study two questions: how large the domination number can be, and how many colour classes must be selected so that no vertex remains isolated.

![Three layers of blue and orange ink overlap around circular perforations.](assets/illustrations/02-intersection.webp)

*Intersection. Overlapping stencils evoke the difference between partial and complete coverage.*

The reduction from colours to intersecting sets is due to Alon, Bucić, Christoph and Krivelevich in [*The power of many colours*](https://doi.org/10.1017/fms.2024.120). A new Lean check covers this reduction, including repeated rows. The asymptotic results still rely on the written arguments. The graph problem concerns the **maximum** domination number at a given order. Section 7 explains why the distinction from a minimum matters.

### 03 · [A computer-assisted four-powers stability bound](manuscripts/03-four-powers.pdf)

**Real inequalities · 4 pages.** [Kitsune Kiriha’s original question](https://math.stackexchange.com/questions/5133689/prove-xx-xy-yx-yy-2-exp-1-e-for-x-y-0) asks about the lower bound $2+e^{-1/e}$ for $x^x+x^y+y^x+y^y$ when $x,y>0$. This note studies a quantitative strengthening. Write $M=\max(x,y)$ and $m=\min(x,y)$; the proposed extra term is

![A small brass sphere rests near the lowest part of an asymmetric stone basin.](assets/illustrations/03-stability.webp)

*Stability. The sphere and basin evoke how moving away from a limiting configuration incurs a penalty.*

$$
\frac{(M-e^{-1})^2+m^{1/e}}{24}.
$$

In particular, if the four-power sum approaches its lower bound, the larger input must approach $1/e$ and the smaller input must approach zero. The argument divides the domain into four regions. The R11 review repeated the exact interval checks on 21 one-dimensional boxes and 351 two-dimensional boxes (175 splits), along with derivative identities and rational tail estimates. These checks cover parts of the argument; the full $1/24$ result is not formalised in Coq, and the coefficient is not claimed to be optimal.

### 04 · [Sharp Merkle multiproof bounds for prescribed intervals](manuscripts/04-range-multiproofs.pdf)

**Theoretical computer science · 7 pages.** How many auxiliary hashes should a verifier budget if it knows the lengths of the requested ranges before it knows their positions? In a perfect binary tree, one placement hits the maximum number of blocks at every level. Requiring at least one hidden leaf between neighbouring ranges leaves the maximum unchanged whenever the ranges still fit.

![Three vermilion bars cross boundaries in a layered blue print.](assets/illustrations/04-ranges.webp)

*Placement. A short interval can straddle a boundary shared by several levels.*

With $2^{20}$ leaves and 16,384 disclosed, one interval needs at most **25** auxiliary digests. The exact worst case rises to **92** for four equal intervals and **125** for at most four intervals of arbitrary lengths. Figure 1 on internal page 5 shows all eleven supplied positions in a smaller example. These counts exclude the data and the encoding of the positions.

[Champine](https://eprint.iacr.org/2021/038) gives proof-size algorithms for specified ranges. [Boyar et al.](https://arxiv.org/abs/2212.10963v4) study arbitrary leaves and contiguous quotes. Here the individual lengths and their order are fixed while the gaps vary. Section 6 gives the comparisons and limitations.

## Verification update · 19 December 2026

The covers of 01–03 record the earlier checks on 18 December. Their PDF files are unchanged.

| Manuscript | Checked in R11 | Scope |
| --- | --- | --- |
| 01 | Coq 8.20.1, 20 modules and recursive `coqchk` | Sharp order, padded construction and fixed-order maximum. No classification of all equality graphs. |
| 02 | Lean 4.25.0, `ColourBridge.fixed_tests` | Section 6, equivalence of the two avoidance formulations. Theorem 7 and Corollary 9 remain written proofs. |
| 03 | Coq 8.20.1 and recursive `coqchk` for $1/48$. Exact interval and algebra checks for $1/24$. | The stronger coefficient still depends on an analytic argument outside the proof assistant. |
| 04 | Lean 4.25.0, `RangeProof.printed_minimax`, `budget_max` and `exactly_r` | Optimum in the recursive subtree model, prescribed lengths, required gaps and run budgets. Hash security and implementation correctness are outside the formalisation. |

The eight-file Lean source manifest has SHA-256 `193e4b81bff4768740cb2b44c2bab709325629772e756fbdcca55cd9260d18ff`. The manifest identifies the private proof snapshot for comparison with a future release. Independent tests covered all 65,814 masks on 1, 2, 4, 8 and 16 leaves.

## Edition, citation and reuse

The four editorial illustrations were created with [Article to Art (A2A)](https://github.com/stlin256/article-to-art). They are conceptual illustrations, not mathematical figures or supporting evidence.

- **Versions.** The first two PDFs retain their R6 inner pages and original pagination, including the historical “private draft” labels. The third is typeset from the R10 note. The fourth is the R11 manuscript, first included in edition 0.2. The dated front covers identify the public reading editions.
- **Citation.** Cite the individual manuscript by title, edition and date, and use a commit-specific PDF link. [Citation examples](CITATION.md) are provided. The curator credit is not a declaration of sole mathematical authorship.
- **Rights and scope.** The PDFs are public for reading and citation. No general reuse licence is granted; rights remain with the respective rights holders. This edition does not distribute the TeX sources, proof projects or checker programs.

**Corrections or prior work?** [Open an issue](https://github.com/stlin256/MathHarvest/issues) with the paper number and the section, page or equation. For a possible earlier result, a citation and the exact statement to compare are particularly useful.

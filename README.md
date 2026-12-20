![MathHarvest public reading edition. The cover depicts the 18-vertex graph in manuscript 01; the seven amber vertices form a clique.](assets/mathharvest-banner.svg)

**English · [简体中文](README_zh.md)**

# Reader’s guide

**Edition 0.5 · 20 December 2026 · Curated by [stlin256](https://github.com/stlin256)**

MathHarvest collects seven AI-assisted research manuscripts in graph theory, extremal combinatorics, inequalities and authenticated data structures. Each PDF starts with a cover note explaining what was checked and what still rests on a written argument. The papers have not been peer reviewed. No claim of priority is made.

## The manuscripts

### 01 · [Total domination, distance parity and the order of an extremal graph](manuscripts/01-sharp-order.pdf)

**Graph theory · 6 pages.** How small can a counterexample to [Graffiti.pc conjecture 302](https://www.uhd.edu/academics/sciences/mathematics-statistics/wowii/) be? Section 4 constructs an 18-vertex graph with 40 edges: its total domination number is **7**, while the two quantities on the other side of the proposed bound sum to **5 + 1**. This is the graph in the banner, with the seven vertices of its clique highlighted.

<a href="assets/illustrations/01-counterexample.webp"><img src="assets/illustrations/01-counterexample.webp" alt="A narrow amber seam splits a dark slab of slate." width="360"></a>

*Counterexample. A single exception breaks an otherwise uniform rule.*

The original reading edition checked those values by direct enumeration. For a positive integer excess $t$, the minimum order is $5t+13$. The R11 check also covers the fixed-order statement. For every $n\ge 18$, the largest possible excess is $\lfloor(n-13)/5\rfloor$.

### 02 · [Intersecting families, diameter-two domination and colour coverage](manuscripts/02-intersecting-families.pdf)

**Extremal combinatorics · 15 pages.** In a diameter-two graph, any two closed neighbourhoods meet. In an edge-coloured complete graph, the sets of colours incident to any two vertices also meet. Sections 1 and 6 use this connection to study two questions: how large the domination number can be, and how many colour classes must be selected so that no vertex remains isolated.

<a href="assets/illustrations/02-intersection.webp"><img src="assets/illustrations/02-intersection.webp" alt="Three layers of blue and orange ink overlap around circular perforations." width="360"></a>

*Intersection. Overlapping stencils evoke the difference between partial and complete coverage.*

The reduction from colours to intersecting sets is due to Alon, Bucić, Christoph and Krivelevich in [*The power of many colours*](https://doi.org/10.1017/fms.2024.120). The R11 Lean check covers this reduction, including repeated rows. The asymptotic results still rely on the written arguments. The graph problem concerns the **maximum** domination number at a given order. Section 7 explains why the distinction from a minimum matters.

### 03 · [A computer-assisted four-powers stability bound](manuscripts/03-four-powers.pdf)

**Real inequalities · 4 pages.** [Kitsune Kiriha’s original question](https://math.stackexchange.com/questions/5133689/prove-xx-xy-yx-yy-2-exp-1-e-for-x-y-0) asks about the lower bound $2+e^{-1/e}$ for $x^x+x^y+y^x+y^y$ when $x,y>0$. This note studies a quantitative strengthening. Write $M=\max(x,y)$ and $m=\min(x,y)$; the proposed extra term is

<a href="assets/illustrations/03-stability.webp"><img src="assets/illustrations/03-stability.webp" alt="A small brass sphere rests near the lowest part of an asymmetric stone basin." width="360"></a>

*Stability. The sphere and basin evoke how moving away from a limiting configuration incurs a penalty.*

$$
\frac{(M-e^{-1})^2+m^{1/e}}{24}.
$$

In particular, if the four-power sum approaches its lower bound, the larger input must approach $1/e$ and the smaller input must approach zero. The argument divides the domain into four regions. The R11 review repeated the exact interval checks on 21 one-dimensional boxes and 351 two-dimensional boxes (175 splits), along with derivative identities and rational tail estimates. These checks cover parts of the argument; the full $1/24$ result is not formalised in Coq, and the coefficient is not claimed to be optimal.

### 04 · [Sharp Merkle multiproof bounds for prescribed intervals](manuscripts/04-range-multiproofs.pdf)

**Theoretical computer science · 7 pages.** How many auxiliary hashes should a verifier budget if it knows the lengths of the requested ranges before it knows their positions? In a perfect binary tree, one placement hits the maximum number of blocks at every level. Requiring at least one hidden leaf between neighbouring ranges leaves the maximum unchanged whenever the ranges still fit.

<a href="assets/illustrations/04-ranges.webp"><img src="assets/illustrations/04-ranges.webp" alt="Three vermilion bars cross boundaries in a layered blue print." width="360"></a>

*Placement. A short interval can straddle a boundary shared by several levels.*

With $2^{20}$ leaves and 16,384 disclosed, one interval needs at most **25** auxiliary digests. The exact worst case rises to **92** for four equal intervals and **125** for at most four intervals of arbitrary lengths. Figure 1 on internal page 5 shows all eleven supplied positions in a smaller example. These counts exclude the data and the encoding of the positions.

[Champine](https://eprint.iacr.org/2021/038) gives proof-size algorithms for specified ranges. [Boyar et al.](https://arxiv.org/abs/2212.10963v4) study arbitrary leaves and contiguous quotes. Here the individual lengths and their order are fixed while the gaps vary. Section 6 gives the comparisons and limitations.

### 05 · [Optimal ordered trees for Merkle interval proofs](manuscripts/05-interval-capacity.pdf)

**Theoretical computer science · 10 pages.** How many records fit if both a single-record proof and every contiguous interval proof must stay within given limits? Keep the records in order and choose the binary tree before the request arrives. Theorem 1 gives the exact capacity, and Section 5 constructs a tree for every feasible size.

<a href="assets/illustrations/05-shape.webp"><img src="assets/illustrations/05-shape.webp" alt="Olive paper folds bridge a row of cream cards and a group of adjacent terracotta cards." width="360"></a>

*Tree shape. The order stays fixed while different folds group neighbouring records.*

At $2^{20}$ leaves, allowing the largest point proof to grow from **20 to 21** auxiliary hashes reduces the best worst-case interval cost from **38 to 23**. Even with unrestricted height, 22 is impossible. At 32 bytes per hash the saving is 480 bytes in the worst case. The interval mean rises from 19.00 to 19.43 for the two layouts in Section 7 when every nonempty interval has equal probability.

**Reading 04 and 05 together.** The 25-hash example in 04 fixes the disclosure length at 16,384. The 38-hash maximum in 05 allows any length, including the two leaves on opposite sides of the root split. Reshaping the tree generally changes its root. Both parties must know the new layout. Section 6 gives the exact leaf counts lost under tighter caps.

**Fixed lengths.** Section 8 checks both layouts in Lean. For 16,384 consecutive leaves the peak falls from 25 to 23. For 524,288 leaves it rises from 20 to 22. Each peak is exact for its specified tree.

### 06 · [Optimal Merkle proofs for gaps in ordered sets](manuscripts/06-gap-proofs.pdf)

**Theoretical computer science · 10 pages.** A verifier who already trusts the strict order of a committed list can check a missing key by opening the records on either side. At an exterior gap, only the boundary record is needed. Each leaf holds one record.

<a href="assets/illustrations/06-gaps.webp"><img src="assets/illustrations/06-gaps.webp" alt="Six ink-drawn swallows on a wire, with a red feather falling between the middle two." width="360"></a>

*Absence. The neighbours mark the empty place.*

With $2^{20}$ records, the best worst-case gap proof costs **38, 22 or 21** auxiliary hashes under point limits of 20, 21 or 22 respectively. Even unrestricted height cannot beat 21 in this model. Under a uniform distribution on gaps, the mean rises from 20.00 to 20.61 for the first and last layouts. Section 7 proves that the sum of all gap costs is exactly the sum of all point costs.

**One more record can shorten the point proof.** First minimize the gap maximum, then the point maximum. At 581,450 records the optimum is (20, 21). At 581,451 it becomes (21, 20). Section 6 proves a reversal in each size band $2^{m-1}<N\le 2^m$ for $m\ge9$, with a new layout allowed at each size.

The corresponding 23-hash guarantee in 05 covers arbitrary contiguous intervals. The bound here is for neighbouring pairs and exterior gaps. Sections 2 and 9 explain why sortedness must be established separately and how [interval leaves in SMRP](https://www.ietf.org/ietf-ftp/internet-drafts/draft-grund-khatoun-pujolle-serhrouchni-smrp-00.html#appendix-F.1) change the comparison.

### 07 · [Batch proofs on binary trees. Extremal laws and sharp stability](manuscripts/07-batch-laws.pdf)

**Extremal combinatorics and authenticated data structures · 13 pages.** Choose two leaves uniformly among six. The complete tree and the tree with two three-leaf children have the same individual leaf depths. Their mean batch sizes differ by just $1/15$ of a hash, yet the probability of an even cost differs by $9/15$. Figure 2 shows all fifteen pairs.

<a href="assets/illustrations/07-batch.webp"><img src="assets/illustrations/07-batch.webp" alt="A screen print of two branching staircases, with high steps placed in lower gaps." width="360"></a>

*Packing a level. The steps above the line illustrate the cost in excess of a budget.*

For any fixed number of uniformly sampled leaves, the complete tree minimizes the expected excess above **every** budget and the caterpillar maximizes it. A tie at either endpoint in mean forces a tie in distribution. The sharp constants controlling the distance to those laws are **9 and 3**. Section 11 constructs arbitrarily large examples. A smaller expected excess can still come with a larger chance of crossing one threshold.

The mean comparison follows from [earlier work on subtree sizes](https://doi.org/10.1007/s11538-025-01522-1). The additional claims concern the entire cost distribution. The cost is the number of auxiliary subtree roots, with no charge for metadata.

## Verification update · 20 December 2026

The covers of 01–03 record the earlier checks on 18 December. Their PDF files are unchanged.

| Manuscript | Checks in R11 (01–04), R12 (05), R13 (06) and R14 (07) | Scope |
| --- | --- | --- |
| 01 | Coq 8.20.1, 20 modules and recursive `coqchk` | Sharp order, padded construction and fixed-order maximum. No classification of all equality graphs. |
| 02 | Lean 4.25.0, `ColourBridge.fixed_tests` | Section 6, equivalence of the two avoidance formulations. Theorem 7 and Corollary 9 remain written proofs. |
| 03 | Coq 8.20.1 and recursive `coqchk` for $1/48$. Exact interval and algebra checks for $1/24$. | The stronger coefficient still depends on an analytic argument outside the proof assistant. |
| 04 | Lean 4.25.0, `RangeProof.printed_minimax`, `budget_max` and `exactly_r` | Optimum in the recursive subtree model, prescribed lengths, required gaps and run budgets. Hash security and implementation correctness are outside the formalisation. |
| 05 | Lean 4.25.0, `Tree.joint_capacity`, `million`, `uniform_error` and `deficit_feasible` | Recursive certificates, optimal shape, a uniform error bound and the finite-difference law, plus fixed-length peaks for two explicit trees. The implementation and distribution tables were checked separately. |
| 06 | Lean 4.25.0, `joint_service`, `frontier`, `absent_price`, `reversal` and `conservation` | Exact joint feasibility, four regimes, sorted natural-number queries, total costs and five concrete layouts. The hash implementation is tested separately. |
| 07 | Lean 4.25.0, `both_extrema`, `both_areas`, `low_sharp_all` and `high_sharp_all` | Integer mask sums, both extrema, event and absolute tail bounds, sharp witnesses and infinite families. Probability normalization and applications are written deductions. |

The R11 eight-file Lean source manifest has SHA-256 `193e4b81bff4768740cb2b44c2bab709325629772e756fbdcca55cd9260d18ff`. The manifest identifies the private proof snapshot for comparison with a future release. Independent tests covered all 65,814 masks on 1, 2, 4, 8 and 16 leaves.

The SHA-256 of the R12 nine-file Lean source manifest is `c59db95ecd08d67a506c8115f261c819bc1739b86e5f1fb5485dc8193208f101`. Independent checks covered 6,918 tree shapes, 352,058 interval queries and 7,820 boundary states.

The SHA-256 of the R13 sixteen-file Lean source manifest is `559ffd85f1694027e6bb4c3b83e76187758301ca706b29e893de88da61693479`. The project reuses five R12 modules. Exhaustive checks covered 23,714 tree shapes and 525,620 requests.

The R14 eighteen-file Lean source manifest has SHA-256 `c815705bd4fa3af48a75adca20d523446aebd5ec399e8facce8576470ed86467`. Independent enumeration checked 521,868 unordered tree shapes through twenty leaves, with 214,021,063 budget comparisons per endpoint.

## Edition, citation and reuse

The seven editorial illustrations were created with [Article to Art (A2A)](https://github.com/stlin256/article-to-art). They are conceptual illustrations, not mathematical figures or supporting evidence.

- **Versions.** The first two PDFs retain their R6 inner pages and original pagination, including the historical “private draft” labels. The third is typeset from the R10 note. The fourth is the R11 manuscript, first included in edition 0.2. The fifth is the R12 manuscript, added in edition 0.3. The sixth is the R13 manuscript, added in edition 0.4. The seventh is the R14 manuscript, added in edition 0.5. The dated front covers identify the public reading editions.
- **Citation.** Cite the individual manuscript by title, edition and date, and use a commit-specific PDF link. [Citation examples](CITATION.md) are provided. The curator credit is not a declaration of sole mathematical authorship.
- **Rights and scope.** The PDFs are public for reading and citation. No general reuse licence is granted; rights remain with the respective rights holders. This edition does not distribute the TeX sources, proof projects or checker programs.

**Corrections or prior work?** [Open an issue](https://github.com/stlin256/MathHarvest/issues) with the paper number and the section, page or equation. For a possible earlier result, a citation and the exact statement to compare are particularly useful.

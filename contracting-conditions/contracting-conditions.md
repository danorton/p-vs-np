# Small sufficient conditions for the contracting hypothesis of “VP ≠ VNP over every field”

Daniel A. Norton

8 December 2026; revised 14 December 2026. Not refereed.

The proof of VP ≠ VNP in [[A](#ref-a)] rests on a flat or a contracting hypothesis on the field K [[A](#ref-a), Definition D.1]. The flat hypothesis is reported for every field [[Sz](#ref-sz)]; whether any field is contracting is open. This note gives small sufficient conditions, in the notation of [[A](#ref-a)].

For a function w on the pairs of a finite set split into two classes P and Q, let In(w) be the sum of w over the pairs inside P or inside Q, and Ac(w) the sum over the pairs across.

As in [[A](#ref-a), Appendix A], a tensor on a finite set of parties has one index for each party; ⟨m⟩_uv is the wire of dimension m between the parties u and v, and a product of wires is a graph tensor [[A](#ref-a), Section A.1]. For a spectral point φ over K on V [[A](#ref-a), Definition A.1], d_φ is the pseudometric on V with φ(⟨m⟩_uv) = m^(d_φ(u,v)) [[A](#ref-a), Lemma A.2]. A price over K on V is a pointwise limit of functions c·d_φ with real c ≥ 0 [[A](#ref-a), Definition A.4]; pull-backs of prices along maps of finite sets are prices.

**Theorem 1.** Suppose that for some c < 3/(2√2) ≈ 1.0607 every price w over K on eight points, split four and four, satisfies In(w) ≤ c·Ac(w). Then K is contracting.

*Proof.* Among the following 4 × 4 matrices over F₂, given by their rows, all differences a_i − a_j and b_i − b_j (i ≠ j) have rank 4 and all differences a_i − b_j have rank 2.

| i | a_i | b_i |
|---|---|---|
| 1 | 0011 / 0010 / 0101 / 1111 | 0011 / 0010 / 0100 / 1100 |
| 2 | 1000 / 0100 / 0010 / 0001 | 1010 / 0101 / 0010 / 0001 |
| 3 | 1010 / 0101 / 1101 / 1011 | 1000 / 0100 / 1110 / 1001 |
| 4 | 0111 / 1110 / 0100 / 1100 | 0110 / 1101 / 0101 / 1111 |

If K is not contracting, Steps 1 to 7 of the proof of [[A](#ref-a), Theorem D.2], with μ = 4 (in its Lean formalization, `thm_alt_rank_price`), show that √rank(a − a′) is a price on the 4 × 4 matrices over F₂, hence, by pull-back, on these eight. For it, In = 24 and Ac = 16√2, so In = (3/(2√2))·Ac > c·Ac. ∎

**Theorem 2.** Suppose that for some c < √10/3 ≈ 1.0541 every price w over K on five points, split three and two, satisfies In(w) ≤ c·Ac(w). Then K is contracting.

*Proof.* Suppose that K is not contracting. By the proof of Theorem 1 and [[A](#ref-a), Proposition C.3], √rank(a − a′) on the eight matrices is the pull-back of the metric of a price space Y, a CAT(0) space whose metric is a price. We write a_i and b_j also for their images in Y, so that |a_i a_k| = |b_j b_l| = 2 for i ≠ k and j ≠ l, and |a_i b_j| = √2. By [[A](#ref-a), Lemma C.4(a)], for x, v ∈ Y and t ∈ [0, 1] exactly one point, the point at t on [x, v], has the distances t|xv| from x and (1 − t)|xv| from v, and its squared distance from every z ∈ Y is at most (1 − t)|zx|² + t|zv|² − t(1 − t)|xv|².

Let c be the point at ½ on [a₁, a₂]. With z = b_j this gives |c b_j| ≤ 1 for every j; as 2 = |b_j b_l| ≤ |b_j c| + |c b_l|, we have |c b_j| = 1 for all j, and c is the point at ½ on [b₁, b₂]. With z = a_i this gives |c a_i| ≤ 1 for every i. For t ∈ [0, 1] let b_j(t) be the point at t on [c, b_j]. With z = a_i, |a_i b_j(t)|² ≤ (1 − t) + 2t − t(1 − t) = 1 + t²; and for j ≠ l, 2 = |b_j b_l| ≤ (1 − t) + |b_j(t) b_l(t′)| + (1 − t′), so |b_j(t) b_l(t′)| ≥ t + t′.

The metric of Y on the five points a₁, a₂, a₃, b₁(⅓), b₂(⅓), split three and two, is a price [[A](#ref-a), Definition A.4], and for it In ≥ 6 + ⅔ = 20/3 and Ac ≤ 6·√(10/9) = 2√10. So In ≥ (√10/3)·Ac and In > 0, hence In > c·Ac. ∎

The bounds used here are the distances of the extremal configuration of [[P](#ref-p), Lemma 2.1(a)] for three points and two poles, in a book with three pages, scaled by ⅓; and √10/3 cannot be raised: by [[P](#ref-p), Theorem 1.1], five points of any CAT(0) space, split three and two, satisfy In ≤ (√10/3)·Ac. As prices are pulled back from CAT(0) spaces [[A](#ref-a), Proposition C.3], every price on five points split three and two satisfies this inequality.

**Six and seven points.** The same points give two more conditions of this kind. On seven points split four and three, a₁, …, a₄ and b₁(½), b₂(½), b₃(½) have In ≥ 15 and Ac ≤ 6√5, so the constant is √5/2 ≈ 1.1180 (the seven matrices themselves give 3/(2√2)). On six points u₁, …, u₄, v₁, v₂, let L(w) = Σ_{i<k} w(u_i, u_k) + 2·w(v₁, v₂) and R(w) = 2·Σ_i w(u_i, v₁) + Σ_i w(u_i, v₂). The points a₁, …, a₄, b₁(t₁), b₂(t₂) with t₁ = (8 + √15)/49 and t₂ = (2 + √15)/11 have L ≥ √(5 − √15)·R. So if for some c < √(5 − √15) ≈ 1.0616 every price w over K on six points satisfies L(w) ≤ c·R(w), then K is contracting. Whether other points give larger constants for six or seven points is open.

**Tensor form.** For positive integers p and q, “q·In(w) ≤ p·Ac(w) for all prices over K on m and n points” holds if and only if, for every ε > 0 and all large N, the product of the wires ⟨2^(qN)⟩_uv over the inside pairs is, over K, a sum of at most 2^(εN) restrictions of the product of the wires ⟨2^(pN)⟩_uv over the across pairs. “Only if” is [[A](#ref-a), Theorem A.6]; “if” follows from [[A](#ref-a), Definition A.1 and Lemma A.2]. These products are the qN-th power of the graph tensor of the disjoint union of K_m and K_n and the pN-th power of that of K_m,n, with one wire ⟨2⟩ on each edge; so the statement says that K_m,n converts into the disjoint union of K_m and K_n at rate q/p, up to subexponentially many summands. Hence a conversion over K of K₄,₄ into two disjoint copies of K₄ at a rate above 2√2/3 ≈ 0.943, for instance 20/21, or of K₃,₂ into disjoint copies of K₃ and K₂ at a rate above 3/√10 ≈ 0.949, for instance 19/20, would make K contracting.

**Where the constants stand.** Every pseudometric on m and n points has In ≤ ((m − 1)/n + (n − 1)/m)·Ac, which is 3/2 on four and four points and 4/3 on three and two. No constant below 1 holds for any field, since cut pseudometrics are prices (see below) and the one that cuts off one point of each class has In = Ac. The prices known to us (Euclidean, tree and cut metrics) embed isometrically in L¹, hence have In ≤ Ac in both theorems. So the hypothesis of Theorem 2 asks for a constant in [1, √10/3), and that of Theorem 1 for one in [1, 3/(2√2)).

**Relation to earlier work.** The principle, that a property which every price has and √rank lacks gives the contracting hypothesis, is Stapleton’s [[St](#ref-st)], with negative type on the 512 matrices of size 3; that condition implies Theorem 1’s. The eight matrices realize, up to the factor √2, the square root of the graph metric of K₄,₄, and that this metric has In = (3/(2√2))·Ac is a case of the proof of [[DM](#ref-dm), Theorem 1]. By [[DM](#ref-dm), Corollary 1] the square root of every metric on five points satisfies In ≤ Ac on three and two points, so Theorem 2 needs points of the price space of √rank that are not matrices. The matrices are four of the five points in each part of an induced K₅,₅ in the graph on the 2 × 2 matrices over F₄ (F₄ written as F₂²) in which two matrices are adjacent when their difference has rank 1. Such a subgraph is constructed before [[GY](#ref-gy), Proposition 7.4] (with q = 16 there), in a graph that [[GY](#ref-gy), Proposition 6.3] and the determinant identify with this one. Four points cannot serve: every pseudometric on four points is a nonnegative combination of cut pseudometrics, and each cut pseudometric is a price over every field (it is d_φ for the rank of a flattening, an example given after [[A](#ref-a), Definition A.1]), so a linear inequality that holds for all prices on four points holds for all pseudometrics there. Conditions of negative type cannot serve on six points: prices are pulled back from CAT(0) spaces [[A](#ref-a), Proposition C.3], which are Ptolemaic (they satisfy Ptolemy’s inequality), and Ptolemaic metrics on at most six points are of negative type [[E](#ref-e), Theorem 9.1], as noted in [[Z](#ref-z)] for the spectral points of that paper.

**Status.** The theorems rest on steps of a proof in [[A](#ref-a)], not on a numbered statement. Theorem 1 was derived by an AI session and derived again by a separate AI session given only the question; the ranks were computed by two programs. Theorem 2 and the conditions on six and seven points were derived by an AI session and proved again by a separate AI session that was given the statements to decide; the constants were checked by programs. The optimality of √10/3 rests on [[P](#ref-p)], a preprint that is not refereed. The mathematics, the literature search, the computations and the text were produced by AI sessions. No expert has reviewed the note.

## References

- <a name="ref-a"></a>**[A]** Claude, “VP ≠ VNP over every field”, 23 November 2026. https://github.com/anthropics/formal-math/tree/main/vp-vnp
- <a name="ref-dm"></a>**[DM]** M. Deza and H. Maehara, “Metric transforms and Euclidean embeddings”, Trans. Amer. Math. Soc. 317 (1990), 661–671. https://doi.org/10.1090/S0002-9947-1990-0974513-6
- <a name="ref-e"></a>**[E]** E. Ercan, “Ptolemaic negative type and the values q(6) and q(7)”, arXiv:2608.20606. https://arxiv.org/abs/2608.20606
- <a name="ref-gy"></a>**[GY]** S. Goryainov and C. H. Yip, “Extremal Peisert-type graphs without the strict-EKR property”, J. Combin. Theory Ser. A 206 (2024), 105887; numbering as in arXiv:2306.00391v3. https://doi.org/10.1016/j.jcta.2024.105887
- <a name="ref-p"></a>**[P]** L. E. Pavesi, “Sharp Two-Pole Inequalities in CAT(0) Spaces: Hypermetric Constants and the Limits of Negative Type”, preprint, version 0.4.1, 13 December 2026. https://doi.org/10.5281/zenodo.25158450
- <a name="ref-st"></a>**[St]** M. D. Stapleton, “Bruhat-Tits CAT(0) Barriers, Sharp mu = 3 Negative-Type Collapse, and Constructive Ultrametric/Tree Contraction in VP != VNP Over Every Field”, 1 December 2026. https://doi.org/10.5281/zenodo.24736752
- <a name="ref-sz"></a>**[Sz]** S. Szeider, “Combining Anthropic’s proof of VP ≠ VNP with OpenAI’s spectral flats: the flat case holds, and the lower bound is quantified”, 28 November 2026. https://doi.org/10.5281/zenodo.24630107
- <a name="ref-z"></a>**[Z]** H. Zhou, “Asymptotic Spectral Geometry and the Complexity of Tensors”, arXiv:2611.38525. https://arxiv.org/abs/2611.38525

<sub>© 2026 Daniel A. Norton. Except where otherwise noted, this work is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/. Quotations and other material from the cited sources are not covered by this license and remain under their owners’ terms.</sub>

<sub>published 2026-12-14 21:08Z · this revision: [contracting-conditions-2026-12-14](https://github.com/danorton/p-vs-np/blob/contracting-conditions-2026-12-14/contracting-conditions/contracting-conditions.md) · previous revision, under an earlier title: [eight-point-condition-2026-12-14](https://github.com/danorton/p-vs-np/blob/eight-point-condition-2026-12-14/eight-point-condition/eight-point-condition.md) · https://github.com/danorton/p-vs-np</sub>

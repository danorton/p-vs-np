# An eight-point condition for the contracting hypothesis of “VP ≠ VNP over every field”

Daniel A. Norton

8 December 2026; revised 11 December 2026. Not refereed.

The proof of VP ≠ VNP in [[A](#ref-a)] rests on a flat or a contracting hypothesis on the field K [[A](#ref-a), Definition D.1]. The flat hypothesis is reported for every field [[Sz](#ref-sz)]; whether any field is contracting is open. This note gives a small sufficient condition, in the notation of [[A](#ref-a)].

For a function w on the pairs of 2n points split into halves P and Q, let In(w) be the sum of w over the pairs inside P or inside Q, and Ac(w) the sum over the pairs across.

As in [[A](#ref-a), Appendix A], a tensor on a finite set of parties has one index for each party; ⟨m⟩_uv is the wire of dimension m between the parties u and v, and a product of wires is a graph tensor [[A](#ref-a), Section A.1]. For a spectral point φ over K on V [[A](#ref-a), Definition A.1], d_φ is the pseudometric on V with φ(⟨m⟩_uv) = m^(d_φ(u,v)) [[A](#ref-a), Lemma A.2]. A price over K on V is a pointwise limit of functions c·d_φ with real c ≥ 0 [[A](#ref-a), Definition A.4]; pull-backs of prices along maps of finite sets are prices.

**Theorem.** Suppose that for some c < 3/(2√2) ≈ 1.0607 every price w over K on eight points, split four and four, satisfies In(w) ≤ c·Ac(w). Then K is contracting.

*Proof.* Among the following 4 × 4 matrices over F₂, given by their rows, all differences a_i − a_j and b_i − b_j (i ≠ j) have rank 4 and all differences a_i − b_j have rank 2.

| i | a_i | b_i |
|---|---|---|
| 1 | 0011 / 0010 / 0101 / 1111 | 0011 / 0010 / 0100 / 1100 |
| 2 | 1000 / 0100 / 0010 / 0001 | 1010 / 0101 / 0010 / 0001 |
| 3 | 1010 / 0101 / 1101 / 1011 | 1000 / 0100 / 1110 / 1001 |
| 4 | 0111 / 1110 / 0100 / 1100 | 0110 / 1101 / 0101 / 1111 |

If K is not contracting, Steps 1 to 7 of the proof of [[A](#ref-a), Theorem D.2] (in its Lean formalization, `thm_alt_rank_price`) show that √rank(a − a′) is a price on the 4 × 4 matrices over F₂, hence, by pull-back, on these eight. For it, In = 24 and Ac = 16√2, so In = (3/(2√2))·Ac > c·Ac. ∎

**Tensor form.** For positive integers p and q, “q·In(w) ≤ p·Ac(w) for all prices over K on n and n points” holds if and only if, for every ε > 0 and all large N, the product of the wires ⟨2^(qN)⟩_uv over the inside pairs is, over K, a sum of at most 2^(εN) restrictions of the product of the wires ⟨2^(pN)⟩_uv over the across pairs. “Only if” is [[A](#ref-a), Theorem A.6]; “if” follows from [[A](#ref-a), Definition A.1 and Lemma A.2]. These products are the qN-th power of the graph tensor of two disjoint copies of K_n and the pN-th power of that of K_n,n, with one wire ⟨2⟩ on each edge; so the statement says that K_n,n converts into two disjoint copies of K_n at rate q/p, up to subexponentially many summands. Hence a conversion over K of K₄,₄ into two disjoint copies of K₄ at a rate above 2√2/3 ≈ 0.943, for instance 20/21, would make K contracting.

**Where the constant stands.** Every pseudometric on eight points, split four and four, has In ≤ (3/2)·Ac (on n and n points the constant is 2(n − 1)/n), no constant below 1 holds for any field, and all prices known to us are of negative type, hence have In ≤ Ac.

**Relation to earlier work.** The principle, that a property which every price has and √rank lacks gives the contracting hypothesis, is Stapleton’s [[St](#ref-st)], with negative type on the 512 matrices of size 3; that condition implies ours. The matrices are four of the five points in each part of an induced K₅,₅ in the graph on the 2 × 2 matrices over F₄ (F₄ written as F₂²) in which two matrices are adjacent when their difference has rank 1. Such a subgraph is constructed before [[GY](#ref-gy), Proposition 7.4] (with q = 16 there), in a graph that [[GY](#ref-gy), Proposition 6.3] and the determinant identify with this one. Six points cannot serve: prices are pulled back from CAT(0) spaces [[A](#ref-a), Proposition C.3], which are Ptolemaic (they satisfy Ptolemy’s inequality), and Ptolemaic metrics on at most six points are of negative type [[E](#ref-e), Theorem 9.1], as noted in [[Z](#ref-z)] for the spectral points of that paper.

**Status.** The theorem rests on steps of a proof in [[A](#ref-a)], not on a numbered statement. It was derived by an AI session and derived again by a separate AI session given only the question; the ranks were computed by two programs. The mathematics, the literature search, the computations and the text were produced by AI sessions. No expert has reviewed the note.

## References

- <a name="ref-a"></a>**[A]** Claude, “VP ≠ VNP over every field”, 23 November 2026. https://github.com/anthropics/formal-math/tree/main/vp-vnp
- <a name="ref-e"></a>**[E]** E. Ercan, “Ptolemaic negative type and the values q(6) and q(7)”, arXiv:2608.20606. https://arxiv.org/abs/2608.20606
- <a name="ref-gy"></a>**[GY]** S. Goryainov and C. H. Yip, “Extremal Peisert-type graphs without the strict-EKR property”, J. Combin. Theory Ser. A 206 (2024), 105887; numbering as in arXiv:2306.00391v3. https://doi.org/10.1016/j.jcta.2024.105887
- <a name="ref-st"></a>**[St]** M. D. Stapleton, “Bruhat-Tits CAT(0) Barriers, Sharp mu = 3 Negative-Type Collapse, and Constructive Ultrametric/Tree Contraction in VP != VNP Over Every Field”, 1 December 2026. https://doi.org/10.5281/zenodo.24736752
- <a name="ref-sz"></a>**[Sz]** S. Szeider, “Combining Anthropic’s proof of VP ≠ VNP with OpenAI’s spectral flats: the flat case holds, and the lower bound is quantified”, 28 November 2026. https://doi.org/10.5281/zenodo.24630107
- <a name="ref-z"></a>**[Z]** H. Zhou, “Asymptotic Spectral Geometry and the Complexity of Tensors”, arXiv:2611.38525. https://arxiv.org/abs/2611.38525

<sub>published 2026-12-11 16:37Z · this revision: [eight-point-condition-2026-12-11](https://github.com/danorton/p-vs-np/blob/eight-point-condition-2026-12-11/eight-point-condition/eight-point-condition.md) · previous revision: [ba5a8b1](https://github.com/danorton/p-vs-np/blob/ba5a8b1761a889fe689c0bea1e8767c45b4dc9fb/eight-point-condition/eight-point-condition.md) · https://github.com/danorton/p-vs-np</sub>

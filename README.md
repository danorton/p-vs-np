# P vs NP

Daniel A. Norton <a href="https://orcid.org/0009-0001-3873-6262"><img src="https://raw.githubusercontent.com/danorton/p-vs-np/main/assets/orcid-id-icon.svg" width="16" height="16" alt="ORCID"></a>

Notes and other material from my study of the P vs NP problem and related questions in complexity theory.

## How this material is made

I use AI tools in this work. Unless a note indicates otherwise, no expert has reviewed any of the work here and none of it is peer reviewed.

## Notes

- [A conditional superlinear circuit lower bound for dense triangle detection](notes/dense-triangle-detection/dense-triangle-detection.md) (28 December 2026): if Lemma 4.1 of [“The matrix multiplication exponent is nine fourths”](https://github.com/openai/math/tree/0364b3e06d1c3b91010358658966a9ae79491f15/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026) (OpenAI, 24 November 2026; preprint, not peer reviewed) holds and some prime characteristic admits no ports in the sense of [“Euclidean geometry in the asymptotic spectrum of tensors”](https://github.com/openai/math/tree/0364b3e06d1c3b91010358658966a9ae79491f15/preprints/Euclidean-geometry-in-the-asymptotic-spectrum-of-tensors-November-24-2026) (OpenAI, 24 November 2026; preprint, not peer reviewed), then every fan-in-two Boolean circuit that detects a triangle in a tripartite graph given by three n × n adjacency matrices has Ω(N√log N) gates for input length N; the same holds for Boolean matrix multiplication and, outside characteristic 2, for the parity of the number of triangles. Under these hypotheses this gives a bound posed as an open problem for dense triangle detection. [[PDF](notes/dense-triangle-detection/dense-triangle-detection.pdf)]

- [The contracting hypothesis of “VP ≠ VNP over every field” implies ports](notes/contracting-implies-ports/contracting-implies-ports.md) (27 December 2026): a field that satisfies the contracting hypothesis of that proof has ports in the sense of the paper “Euclidean geometry in the asymptotic spectrum of tensors”; so, under variable-count Weak ETH, no field of characteristic 0 satisfies the contracting hypothesis, and the square root of the rank is a price on every space of matrices over 𝔽<sub>2</sub> over every such field. [[PDF](notes/contracting-implies-ports/contracting-implies-ports.pdf)]

- [A barrier for restrictions of K<sub>2,3</sub> with stabilizer codes at the poles](notes/stabilizer-barrier/stabilizer-barrier.md) (24 December 2026): restrictions of K<sub>2,3</sub> that use a stabilizer code at the two poles, with any maps at the other three sites, cannot reach the elliptic frontier of an open problem posed by whetstone-math, except at its two end points, when the exponent of matrix multiplication exceeds 3/√2, although asymptotic restrictions reach part of that frontier over every field; the note also says how far the barrier extends. [[PDF](notes/stabilizer-barrier/stabilizer-barrier.pdf)]

- [Small sufficient conditions for the contracting hypothesis of “VP ≠ VNP over every field”](notes/contracting-conditions/contracting-conditions.md) (first version 14 December 2026; version 8, 24 December 2026): a family of conditions on prices over five points with an exact limit, which includes a bound on the exponent of matrix multiplication; conditions over six to nine points; and a family of conditions whose constants approach √2. Each makes a field contracting in the sense of that proof. [[PDF](notes/contracting-conditions/contracting-conditions.pdf)]

  Earlier notes, superseded by the note above; its status paragraph replaces theirs, and it limits the statement “Six points cannot serve” of the 8–11 December note to conditions of negative type:

  - [“Five- and eight-point conditions …”](https://github.com/danorton/p-vs-np/blob/eight-point-condition-2026-12-14/eight-point-condition/eight-point-condition.md) (14 December 2026)
  - [“An eight-point condition …”](https://github.com/danorton/p-vs-np/blob/eight-point-condition-2026-12-11-2/eight-point-condition/eight-point-condition.md) (8–11 December 2026)

## License

© 2026 Daniel A. Norton. Except where otherwise noted, the material in this repository is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/; see [LICENSE](LICENSE). Quotations and other material from the cited sources are not covered by this license and remain under their owners’ terms. The ORCID icon ([assets/orcid-id-icon.svg](assets/orcid-id-icon.svg)) belongs to ORCID, Inc. and is not covered by this license.

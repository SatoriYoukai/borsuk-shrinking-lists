# Sharp thresholds for equivariant covers and shrinking lists in four dimensions

[Read the paper](main.pdf) · [Theorem 1 and the Borsuk criterion](main.pdf#page=2) · [LaTeX](main.tex) · [Checksums](SHA256SUMS)

Take four unit balls whose centers form a regular tetrahedron of squared circumradius `r`. Keep their intersection up to signed height 1/2 above the hyperplane spanned by the centers. We ask for five sets of diameter strictly less than one that the three tetrahedral half-turns permute.

**The same thresholds hold for a more flexible rule.** Give each point a nonempty list of colors that may depend on the finite diameter-one configuration containing it. Unit neighbors must have disjoint lists. Adding points may only shrink existing lists. A single action on the colors must respect all three half-turns. Success means that some action works. Failure excludes every action.

| Region, for 0 < r ≤ 1 | Where five colors fail for both problems |
| --- | --- |
| With the additional constraint of lying in the smallest ball containing the tetrahedron | From 0.301678156… through 0.356022391…, both endpoints included. Six colors suffice. |
| Without that ball constraint | From 0 (excluded) through 0.356022391… (included). |

The paper gives the exact constants. A family of [tests with at most nine points each](main.pdf#page=8) witnesses failure. Different tests can be incompatible with one another. These results place no such restriction on a partition chosen separately for each set.

**Application.** A diameter-one set in four dimensions has a partition into at most five sets of smaller diameter if four unit balls containing it have centers forming a regular tetrahedron of squared edge length greater than (4 + √7)/7. This sufficient condition leaves the general four-dimensional Borsuk problem open.

The starting point was [Sager611’s 28-point obstruction](https://github.com/Sager611/riemann/blob/e359585cbc357d214920880a73748ffc9b470fd2/Borsuk/agents/borsukball4/BARRIER.md) for fixed covers. Here only exact unit edges in [compatible stars](main.pdf#page=3) force colors. The [second forcing step](main.pdf#page=5) reaches the lower endpoint. The [cover constructions](main.pdf#page=9) give the converse. The proof requires no numerical certificates.

## Rebuilding

Run `sha256sum -c SHA256SUMS` before rebuilding. The PDF was produced with Tectonic 0.17.0 using `SOURCE_DATE_EPOCH=1798626600 tectonic main.tex`. The fixed timestamp is for reproducible builds. See the Git history for publication dates.

## Contributions

Siyuan Li organized the project and set its goals and review criteria. Google Antigravity’s Gemini 4 Neon proposed an earlier approach using five functions tested on six-point configurations. OpenAI Codex with GPT models developed the list formulation, constructions and proofs, wrote the paper and conducted internal reviews. There has been no independent human verification.

# The cost of partial information about analytic matrix functions

**AI-generated research draft for independent review · Matrix functions v0.1 · 13 December 2026**

**How hard is it to compute a small fraction of a matrix function exactly?**

For non-affine primary analytic matrix functions such as the matrix exponential, Theorem A proposes a lower bound proportional to the exact real tensor rank of matrix multiplication. The model allows partial exact output and advice within a joint dimension budget. Lemma 3 gives the transfer argument. Ordinary numerical approximation is outside the claim.

**Full proof text** · [Matrix-functions.tex](Matrix-functions.tex) ([plain text](https://raw.githubusercontent.com/breadslightlystale/matrix-functions/main/Matrix-functions.tex))

[Versioned release](https://github.com/breadslightlystale/matrix-functions/releases/tag/v0.1) · [Citation](CITATION.cff) · [Research index](https://github.com/breadslightlystale)

[Paper](Matrix-functions.pdf) · [One-page summary](Matrix-functions-summary.pdf) · [LaTeX and BibTeX](Matrix-functions-source.zip) · [Reproducible checks](Matrix-functions-supplement.zip)

[Referee brief](Matrix-functions-referee.md) · [Adversarial review](Matrix-functions-review.md) · [References](CITATIONS.md) · [Release notes](RELEASE-v0.1.md)

Suppose a circuit computing the matrix exponential gets only one percent of the entries exactly right. The correct positions may change with the input. How much can this save?

## Main claim

For a non-affine primary analytic matrix function under the domain conditions of Theorem A, the proposed lower bound is a constant times the exact real tensor rank of square matrix multiplication. The cost counts scalar inputs to gates. Fixed affine maps and copying are free.

Write $N=n^2$, let $q$ count real numbers provided by a helper, and let $d$ bound the Hausdorff dimension of a fixed set containing the output errors. With positive-measure success, fixed $0<\varepsilon\le1$ and sufficiently large $n$, Theorem A gives

$$
d+q\le(1-\varepsilon)N \quad\Longrightarrow\quad s\ge c_\varepsilon\,\mathrm{R}_{\mathbb R}(n).
$$

- Exact agreement in at least 1% of entries without help suffices. The circuit need never identify the correct entries.
- Exact output with up to 99% of the output dimension supplied in advice also suffices.
- Both examples use the same budget. One cannot take both allowances in full at once.

Locally Lipschitz gates require locally Lipschitz help. The second model permits arbitrary help with countably many continuously differentiable branches. Success on an isolated input, uniform numerical tolerance alone and finite Boolean tables are outside the claim.

The comparison gives at least quadratic cost by an elementary dimension argument. Page 14 records a stronger numerical consequence if one invokes an external tensor-rank result. The proof of the comparison does not need it. Constants can be very small.

## Reading order

| Pages | Topic |
|---|---|
| 1–4 | Cost model, error budgets, local linearisation and the two possible multiplication orientations |
| 5–6 | Lemma 3, a transfer test that works at a generic successful input |
| 7–11 | Analytic matrix functions, including algebraic and transcendental cases |
| 12–13 | Theorems B and C on linear operators and regular Riccati equations |
| 14 | Scope, comparisons and provenance |
| 15–18 | Separate proof of Theorem D for symmetric matrices |

The direct operator application in Theorem B has a matching upper bound. No such general upper bound is claimed for every analytic target. These results concern mathematical circuit models. They give no numerical runtime estimate.

## Reproduction

Extract [the supplement](Matrix-functions-supplement.zip) and run the following in its directory with Python 3.10 or later and NumPy installed.

~~~sh
sha256sum -c SHA256SUMS
sh replay.sh
~~~

On macOS use `shasum -a 256 -c SHA256SUMS`. Rebuild the paper and summary with `sh build.sh` inside the extracted [source archive](Matrix-functions-source.zip) with pdfLaTeX installed. The root manifest covers all other files here. Each inner archive has its own manifest.

## Research, review and reuse

ChatGPT 6.3 Astra led the research and drafted the proofs. Further AI-assisted work reviewed the arguments and prepared the release. The human coordinator organised the work without independently verifying the mathematics. This independent work is not an OpenAI publication. No formal verification, priority or endorsement is claimed.

Please report objections, earlier results or reproduction failures through GitHub Issues, including the version and first disputed step. Original materials are dedicated under [CC0 1.0 Universal](LICENSE) to the extent permitted by law. Third-party materials and dependencies retain their own terms.

The linked TeX files are exact copies of the paper sources in the published archives. For a local build, use the complete source ZIP for the relevant paper. The checksums on this branch include the added files. For the original release, use the manifest at its tag.

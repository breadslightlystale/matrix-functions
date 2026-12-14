# Matrix functions v0.1 · Internal adversarial review

**13 December 2026 · AI-assisted review for external scrutiny**

The available reviews found no counterexample to Theorems A–C. Their coverage of Theorem D differed. The current draft expands the symmetric case and requests a fresh check of that appendix. The proof of A for general matrices and the proofs of B and C do not use D. All depend on the core transfer. No formal verification or independent specialist sign-off is claimed.

## Can the cost disappear into advice?

A helper can encode arbitrarily much information in a real number. The lower bound concerns what the specified gates can recover. In the locally Lipschitz model, differentiation is applied to the composed signals where they are jointly differentiable. Local Lipschitz continuity carries a displacement of order smaller than the step to another such displacement, giving the needed kernel inclusion even when a gate itself is nondifferentiable.

For arbitrary help, freeze one choice of continuously differentiable branches before using the inverse function theorem. A residual minor of size $p>d+q$ puts successful pairs in charts of Hausdorff dimension at most $d+m-p+q<m$. After projection the exceptional data form a null set. Countably many charts and branch choices cover every such witness before any advice function is selected. Uncountable branch families would require a different argument.

The theorem requires success on a positive-measure set. One generic point can then be chosen for the algebraic argument. A circuit working at a single prescribed point does not satisfy the theorem.

## Can the transfer fail when nullspaces pair to zero?

In Lemma 2 the two maximal ranks have simultaneous witnesses because two nonzero minors have nonzero product as polynomials. Restricting the dominant pairing to the kernels loses at most $b(2M_1+M_2)$ rank. The displayed inequality on page 4 leaves enough row pairing to lift the product and annihilate the other orientation.

Lemma 3 accommodates a singular pencil. The witnessing minor bounds the sum of the smallest finite orders and leaves at least a fixed fraction positive and bounded. Differentiating a Smith basis contributes only terms divisible by $t^j$ on the selected block. At order $j-1$ these drop out. Ordinary differentiation supplies $jI$, whereas field derivations express the same coefficient through the paid slots. Characteristic zero is essential. No regularity of slot choices along a curve is needed.

## What if the slot matrix is the exact derivative?

The original commutator test can vanish at the starting point. In Section 8 only the target pair moves. Conjugating the slot matrix as well would defeat this test. The supplemental exact-arithmetic check takes rational diagonal matrices, their exact inverse or square-root derivatives, and a Vandermonde similarity of the target alone. Both initial test operators vanish. After similarity the ranks modulo 1009 are 30, 56 and 90 for sizes 6, 8 and 10 in each example. These equal $n^2-n$, the dimension of the off-diagonal space in a simultaneous eigenbasis. This checks specific examples. Both functions can also be handled by the low-degree branch.

In Section 7 the Wronskian exclusion is fixed independently of the slot matrix. At coincident eigenvalues the determinant involves the characteristic polynomial of that fixed matrix evaluated at the nonconstant derivative of the scalar function. This prevents an identity. In Section 8 the actual curve is obtained from a nonzero coefficient polynomial in the generator. The repaired shift operator is used for the rank comparison alone.

## Parameters and regular solutions

In Theorem B, fixing the first matrix leaves the linear wiring constant. A rank decomposition of each direct product term gives the matching upper bound. The inverse problem has only the stated lower bound. In Theorem C the shifted parameter depends on the solution. The polynomial map from the shifted parameter and the symmetric solution to program and data sends the nongeneric set into a null set of the same ambient dimension. Choosing a measurable null cover permits Fubini without assuming a measurable selection of successful inputs.

## The symmetric extension

The extra argument is required because a general similarity may move symmetric matrices out of the symmetric subspace.

- The low-degree proof averages the two ordered multipliers on each symmetric unit.
- The common group controls the diagonal differential. Varying one seed on a different seed's private group contributes only to their off-diagonal equation. A polynomial vanishing on the two groups would have to contain both curve factors, exceeding the allowed degree in the first variable.
- On the two outside spaces a boundary repair is supported on exceptional columns and dual rows. Charging their intersection once gives rank loss at most twice the boundary count. On transposed shifts both the direction and the weights reverse. The surviving power is again one.
- The limiting rank estimate for the repaired pair must first hold at a finite parameter. Subtract the repair costs there, then use a minor of the original operator for the Taylor argument. The final fractional loss is at most $46/h<\varepsilon/2$.

The finite seed checks exercise the identities in small cases. The passage to an open family, the uniform cutoff and the asymptotic dimension bound remain mathematical review targets.

## What was reproduced

All three scripts reproduced the original diagnostics in normal and isolated Python execution. The revised applications script includes the additional checks with the exact derivative held fixed. The scripts share field routines. These checks do not prove the real analysis, asymptotic assertions or priority. See the [referee brief](Matrix-functions-referee.md) for targeted questions.

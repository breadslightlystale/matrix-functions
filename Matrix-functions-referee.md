# Matrix functions v0.1 · Referee brief

[Paper](Matrix-functions.pdf) · [Internal review](Matrix-functions-review.md) · [Reproducible checks](Matrix-functions-supplement.zip)

Please report the first unsupported inference, the weakest repair you can see, and the results that survive. The appendix was less thoroughly checked in one of the initial reviews and merits particular scrutiny.

1. **Theorem D, pages 15–18.** Try to break the Jacobian argument in Lemma 4 on the common and private evaluation groups. Does the nonvanishing polynomial give a cutoff depending only on the dimension fraction? Can the repairs cost more than the claimed sum of boundary columns and dual rows? Check the transpose shift under reciprocal weights, padding of skew outputs and the return from repaired to original operators.
2. **Lemma 3, pages 5–6.** Allow singular series with infinite Smith exponents. Check the extension through the actual slot values without differentiating a selection rule. Compare the two differentiated identities at order $j-1$. Verify the factor $j$, the tensor-rank count and the field conversion.
3. **Lemma 2, page 4.** Can the two rank maxima be attained simultaneously? Check the kernel-to-image perturbation, rank loss on restriction and linear lifts cancelling the transposed orientation.
4. **Lemma 1, page 3.** Allow nondifferentiability throughout a gate's incoming image. In the arbitrary-help case test nonmeasurable choices, the product dimension inequality and whether the exceptional set is chosen independently of all advice.
5. **Low-degree branch, pages 7–9.** Check connectedness and genericity, ordered noncommuting products, tangency, and why the Wronskian exclusion is independent of the slot matrix. Check uniformity when the function varies with size.
6. **Other branch, pages 10–11.** Keep the error operator fixed in the original coordinates, even when equal to the true derivative. Verify the rank loss from boundary columns, centralizer dimension and both order estimates. Can the point-dependent change of basis be replaced by a constant generator?
7. **Theorems B and C, pages 12–13.** Check the fixed wiring under a free program, the direct upper bound, and the exceptional-image argument for the solution-dependent parameter in the Riccati equation.
8. **Prior art.** Please distinguish exact reductions on special inputs from partial success on a positive-measure set. The separate question of the numerical rank exponent is outside the main proof.

Corrections and reproduction reports are welcome through Issues. Include the version and page or the exact command and environment.

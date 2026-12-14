# Matrix functions v0.1 · Sources and scope

Page 14 of the [manuscript](Matrix-functions.pdf) compares related work. The [source archive](Matrix-functions-source.zip) includes BibTeX entries.

## Matrix functions and local forms

- Nicholas J. Higham and Lijing Lin, [Matrix Functions: A Short Course](https://eprints.maths.manchester.ac.uk/2067/1/covered/MIMS_ep2013_73.pdf), MIMS EPrint 2013.73. Background on primary matrix functions and their derivatives.
- Nicholas J. Higham, [Functions of Matrices](https://doi.org/10.1137/1.9780898717778), SIAM, 2008. Background on the analytic and numerical setting.
- Massimo Franchi and Paolo Paruolo, [Inversion of regular analytic matrix functions: Local Smith form and subspace duality](https://doi.org/10.1016/j.laa.2011.05.005), Linear Algebra and its Applications 435 (2011), 2896–2912. Local Smith forms and Jordan chains are classical. The proposed step in Lemma 3 compares a coefficient under two different differentiations.
- [Stacks Project, Tag 054K](https://stacks.math.columbia.edu/tag/054K). Appendix A uses Chevalley's theorem for the projection of a constructible set of finite-dimensional algebraic data.

## Complexity comparisons

- Andrej Bogdanov, Krishnamoorthy Dinesh, Yuval Filmus, Yuval Ishai, Avi Kaplan and Sruthi Sekar, [Bounded Simultaneous Messages](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.FSTTCS.2023.23), FSTTCS 2023. Compare Theorem 13 for arithmetic matrix multiplication with separate preprocessing.
- Shuichi Hirahara and Nobutaka Shimizu, [Error-Correction of Matrix Multiplication Algorithms](https://eccc.weizmann.ac.il/report/2025/031/), ECCC TR25-031, 2025. This concerns algorithmic reductions over finite fields. The present arguments use real inputs and a joint dimension budget for errors and advice.
- OpenAI, [The matrix multiplication exponent is nine fourths](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/README.md), 24 November 2026 preprint. Only the optional numerical consequence on page 14 uses this external result. The comparison with exact real tensor rank and the elementary quadratic consequence stand independently of this reference.

## Development history

An earlier project note, *Matrix multiplication with free help and low-dimensional errors*, treated matrix multiplication using Jordan chains. Lemma 3 generalises the mechanism to matrix curves. Theorem B recovers the main asymptotic product claim on raw data. The earlier note also includes separate encoding and finite rank-error results. This paper is self-contained. Neither the earlier note nor its tests are required dependencies.

Priority searches are incomplete. Please cite any closer results through GitHub Issues, specifying the gate model, success criterion, allowed preprocessing and type of approximation.

# A Linear Non-Gaussian Acyclic Model (LiNGAM) for Causal Discovery

> Paper presentation · Seminar in Representation Learning · ETH Zürich (Fall 2025)

<br>

This repository contains my part of a group presentation of:

Shimizu, S., Hoyer, P. O., Hyvärinen, A., Kerminen, A. (2006). *A linear non-Gaussian acyclic model for causal discovery*. Journal of Machine Learning Research, 7(10). https://jmlr.org/papers/volume7/shimizu06a/shimizu06a.pdf


<br>



## LiNGAM algorithm

### Overview

<img width="1143" height="404" alt="image" src="https://github.com/user-attachments/assets/d424483b-3725-4df5-846f-4aa29d78d031" />


LiNGAM is a **causal discovery method** that recovers the full causal graph from **purely observational data**, under the assumption of a linear combination of variables in an acyclic, causal structure, with no unobserved confounders, and with mutually independent, **non-Gaussian noise**. This makes the causal direction uniquely identifiable, unlike in the Gaussian case where multiple causal graphs are consistent with the same data. **ICA** recovers the unmixing matrix ${\color{#FF8000}\mathbf{W}} = {\color{olive}\mathbf{M}}^{-1}$, which, after permuting rows to non-zero diagonals, and then scaling to unit diagonals, yields ${\color{red}\hat{\mathbf{B}}} = \mathbf{I} - {\color{#FF8000}\mathbf{W}}$, the matrix of direct causal effects. A final permutation into strictly lower triangular form recovers the causal ordering and the full causal graph.

<br>

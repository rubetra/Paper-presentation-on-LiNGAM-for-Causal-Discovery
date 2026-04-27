# A Linear Non-Gaussian Acyclic Model (LiNGAM) for Causal Discovery

> Paper presentation · Seminar in Representation Learning with Dr. Julius von Kügelgen · ETH Zürich (Fall 2025)

<br>

This repository contains my part of a group presentation of:

Shimizu, S., Hoyer, P. O., Hyvärinen, A., Kerminen, A. (2006). *A linear non-Gaussian acyclic model for causal discovery*. Journal of Machine Learning Research, 7(10). https://jmlr.org/papers/volume7/shimizu06a/shimizu06a.pdf


<br>



## LiNGAM algorithm

### Overview

<img width="2184" height="336" alt="image" src="https://github.com/user-attachments/assets/b5db9ebf-83ba-4717-b816-b58f820467b4" />

<img width="1029" height="251" alt="image" src="https://github.com/user-attachments/assets/c6cb879a-b12c-4d21-9abf-d402fe61a3f6" />


LiNGAM is a **causal discovery method** that recovers the full causal graph from **purely observational data**, under the assumption of a linear combination of variables in an acyclic, causal structure, with no unobserved confounders, and with mutually independent, **non-Gaussian noise**. This makes the causal direction uniquely identifiable, unlike in the Gaussian case where multiple causal graphs are consistent with the same data. 

Representing the data as a linear, invertible mixture of independent, non-Gaussian components: $\textbf{x} = {\color{olive}\textbf{(I-B)}^{-1}}{\color{mediumblue}\textbf{e}}  :=  {\color{olive}\textbf{M}}{\color{mediumblue}\textbf{e}}$, **ICA** recovers the unmixing matrix ${\color{#FF8000}\textbf{W}} = {\color{olive}\textbf{M}}^{-1}$, which, after permuting rows to non-zero diagonals, and then scaling to unit diagonals, yields ${\color{red}\hat{\textbf{B}}} = \textbf{I} - {\color{#FF8000}\textbf{W}}$, the matrix of direct causal effects. A final permutation into strictly lower triangular form recovers the causal ordering and the full causal graph.

<br>

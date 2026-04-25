# A Linear Non-Gaussian Acyclic Model (LiNGAM) for Causal Discovery

> Paper presentation · Seminar in Representation Learning · ETH Zürich (Fall 2025)

<br>

This repository contains my part of a group presentation of:

Shimizu, S., Hoyer, P. O., Hyvärinen, A., Kerminen, A. (2006). *A linear non-Gaussian acyclic model for causal discovery*. Journal of Machine Learning Research, 7(10). https://jmlr.org/papers/volume7/shimizu06a/shimizu06a.pdf


<br>

## Overview

### LiNGAM algorithm

<img width="1143" height="404" alt="image" src="https://github.com/user-attachments/assets/d424483b-3725-4df5-846f-4aa29d78d031" />


LiNGAM is a causal discovery method that recovers the full causal graph from purely observational data. Assuming **non-Gaussian noise** makes the causal direction uniquely identifiable, unlike in the Gaussian case where multiple causal graphs are consistent with the same data.

The algorithm exploits this by framing causal discovery as an **Independent Component Analysis (ICA)** 
problem. The observed variables **x** can be written as a linear mixture of independent non-Gaussian 
noise terms **e**:

$$\mathbf{x} = \mathbf{M}\mathbf{e}$$

<img width="1972" height="668" alt="image" src="https://github.com/user-attachments/assets/e2d60e73-2d03-42cc-a43c-de0f2e8770ea" />

<img width="968" height="397" alt="image" src="https://github.com/user-attachments/assets/53b527f8-0651-4f6f-9523-5f023edcc081" />

<img width="964" height="387" alt="image" src="https://github.com/user-attachments/assets/2ccf5bcf-9631-4285-afd1-46ae3c3db095" />


ICA recovers the unmixing matrix $\mathbf{W} = \mathbf{M}^{-1}$, which — after permuting rows to a 
non-zero diagonal and scaling to unit diagonal — yields $\hat{\mathbf{B}} = \mathbf{I} - \mathbf{W}$, 
the matrix of direct causal effects. A final permutation into strictly lower triangular form recovers 
the causal ordering and the full causal graph.

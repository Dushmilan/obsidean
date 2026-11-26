## Definition

A matrix with $A^T = A$ is **symmetric**. Symmetric matrices are the well-behaved royalty of linear algebra — the **spectral theorem** guarantees all of this at once:

1. All eigenvalues are **real** (no complex surprises).
2. Eigenvectors from distinct eigenvalues are **orthogonal**.
3. $A$ diagonalises **orthogonally**: $A = Q\Lambda Q^T$ with $Q^TQ = I$ — no defective symmetric matrix exists.

## The Intuition

Symmetry ($a_{ij} = a_{ji}$) means the transformation treats every pair of directions even-handedly — no shearing favouritism. That even-handedness forces the eigen-axes to be mutually perpendicular: the matrix can only stretch along clean orthogonal directions, never shear. So while general matrices *might* diagonalise (see [[When Diagonalisation Fails]]), symmetric ones *must* — with an orthonormal $S = Q$ that makes $S^{-1} = S^T$ free.

## Why $Q\Lambda Q^T$ is the best factorisation in the course

- **No inverse to compute**: $Q^{-1} = Q^T$ — diagonalisation without elimination.
- **Powers and exponentials trivial**: $A^k = Q\Lambda^kQ^T$.
- **Geometry readable**: $A$ stretches space by $\lambda_i$ along orthonormal axes $\mathbf{q}_i$ — ellipsoids, not parallelepipeds. The quadratic form $\mathbf{x}^TA\mathbf{x} = \sum \lambda_i(\mathbf{q}_i^T\mathbf{x})^2$ exposes minima/maxima per axis (gateway to [[Positive Definite Matrices]]).
- **Ubiquitous**: covariance matrices ($X^TX$), Hessians of smooth functions, graph Laplacians, quantum observables — nature keeps handing us symmetric matrices, and the spectral theorem is why they're tractable.

## Worked Examples

**Example 1 — royalty workout.** $A = \begin{bmatrix}3&1\\1&3\end{bmatrix}$ (met before in [[Eigenvalues and Eigenvectors]]): eigenvalues $4, 2$, unit eigenvectors $\mathbf{q}_1 = \frac{1}{\sqrt{2}}(1,1)$, $\mathbf{q}_2 = \frac{1}{\sqrt{2}}(1,-1)$. So $A = Q\,\mathrm{diag}(4,2)\,Q^T$ — verify by multiplying out: the off-diagonals $\frac{4-2}{2} = 1$ ✓, diagonals $\frac{4+2}{2} = 3$ ✓.

**Example 2 — reality forced.** $B = \begin{bmatrix}1&2\\2&1\end{bmatrix}$: characteristic polynomial $(1-\lambda)^2 - 4$, eigenvalues $3, -1$ — real, as guaranteed. A non-symmetric matrix with the same diagonal could easily have gone complex; symmetry forbids it. (Proof sketch: $\lambda|\mathbf{x}|^2 = \mathbf{x}^TA\mathbf{x} = \overline{\mathbf{x}^TA\mathbf{x}} = \bar{\lambda}|\mathbf{x}|^2$, so $\lambda = \bar{\lambda}$.)

**Example 3 — orthogonality for free.** Eigenvectors of Example 1, $(1,1)$ and $(1,-1)$: dot product $0$ without Gram-Schmidt lifting a finger. For symmetric $A$ with $A\mathbf{x} = \lambda\mathbf{x}$, $A\mathbf{y} = \mu\mathbf{y}$: $\lambda(\mathbf{x}^T\mathbf{y}) = \mathbf{x}^TA\mathbf{y} = \mu(\mathbf{x}^T\mathbf{y})$, so $\lambda \ne \mu$ forces $\mathbf{x}^T\mathbf{y} = 0$.

**Key insight:** symmetry buys reality, orthogonality, and inverse-free diagonalisation in one stroke — which is why covariance, Hessians, and Laplacians are all analysed this way.

## Connections

- [[Positive Definite Matrices]] — symmetric with all $\lambda > 0$: minima and energy
- [[Diagonalisation]] · [[When Diagonalisation Fails]] — symmetric matrices never fail
- [[Singular Value Decomposition]] — SVD is the spectral theorem applied to $A^TA$ and $AA^T$ (cluster 19)


**Up:** [[18 Symmetric Positive Definite_Index]] · [[Maths]]

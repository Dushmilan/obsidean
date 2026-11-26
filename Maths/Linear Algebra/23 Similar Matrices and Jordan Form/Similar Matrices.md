## Definition

Two matrices $A$ and $B$ are **similar** if $B = M^{-1}AM$ for some invertible $M$. Similarity is the "same linear transformation, different coordinates" relation — an equivalence relation (reflexive, symmetric, transitive).

Similar matrices share: eigenvalues, determinant, trace, rank, number of independent eigenvectors, Jordan form, characteristic polynomial. They need not share eigenvectors, nullspace, or column space.

## The Intuition

$A$ and $M^{-1}AM$ describe the same linear map $T$ in two different bases. $M$ converts old coordinates to new; $M^{-1}AM$ is $T$ expressed in the new basis. So properties that depend only on the map itself (eigenvalues, determinant, trace) are invariant; properties tied to a particular coordinate system (eigenvectors, nullspace) are not.

## Worked Examples

**Example 1 — changing bases.** Let $A = \begin{bmatrix}0&1\\-1&0\end{bmatrix}$ (90° rotation in standard basis). With new basis vectors $(1,1), (1,-1)$ via $M = \begin{bmatrix}1&1\\1&-1\end{bmatrix}$, compute $M^{-1}AM = \begin{bmatrix}0&-1\\1&0\end{bmatrix}$ — rotation by $-90°$ in the new coordinates. Same map, different appearance.

**Example 2 — not similar despite same eigenvalues.** $A = \begin{bmatrix}2&1\\0&2\end{bmatrix}$ and $B = \begin{bmatrix}2&0\\0&2\end{bmatrix}$ both have $\lambda = 2$ (double), but $A$ is defective (one eigenvector) while $B = 2I$ is diagonal. Same eigenvalues, different Jordan forms → not similar.

## Traps

- **Same eigenvalues $\nRightarrow$ similar.** You need the same Jordan structure (same eigenvector counts per eigenvalue), not just the same characteristic polynomial.
- **Similarity $\ne$ equivalence.** $B = M^{-1}AM$ (same map, new basis) is stricter than $B = PAQ$ (change bases of domain and codomain independently — that's SVD territory).

## Connections

- [[Jordan Form]] — the canonical representative of each similarity class (same lecture)
- [[Diagonalisation]] — diagonalisable matrices are similar to a diagonal matrix (cluster 17)
- [[Eigenvalues and Eigenvectors]] — similarity preserves the spectrum (cluster 16)

**Up:** [[23 Similar Matrices and Jordan Form_Index]] · [[Maths]]

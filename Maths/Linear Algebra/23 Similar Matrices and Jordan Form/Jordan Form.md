## Definition

Every square matrix $A$ is similar to a **Jordan matrix** $J$:

$$J = M^{-1}AM = \mathrm{diag}(J_1, J_2, \dots)$$

where each Jordan block $J_k(\lambda) = \begin{bmatrix}\lambda&1&&\\&\lambda&\ddots&\\&&\ddots&1\\&&&\lambda\end{bmatrix}$ has one eigenvalue on the diagonal and 1's on the superdiagonal. The number of blocks for $\lambda$ equals $\dim N(A - \lambda I)$ (geometric multiplicity); the total size of $\lambda$-blocks equals its algebraic multiplicity.

## The Intuition

Diagonalisation fails when there aren't enough independent eigenvectors (defective matrices). Jordan form is the best possible replacement: it keeps the matrix as close to diagonal as possible, putting the "missing" eigenvectors as 1's on the superdiagonal. Powers and exponentials are still computable: $J_k(\lambda)^k$ and $e^{J_k t}$ have closed forms involving $t^m e^{\lambda t}$.

## Worked Examples

**Example 1 — defective matrix.** $A = \begin{bmatrix}2&1\\0&2\end{bmatrix}$: $\lambda = 2$ double, but $\dim N(A-2I) = 1$ (only $(1,0)$). Jordan form $J = A$ itself (already one $2\times2$ block). Generalised eigenvector: $(A-2I)\mathbf{v}_2 = \mathbf{v}_1$ gives $\mathbf{v}_2 = (0,1)$.

**Example 2 — Jordan blocks and $e^{At}$.** For $J = \begin{bmatrix}\lambda&1\\0&\lambda\end{bmatrix}$, $e^{Jt} = e^{\lambda t}\begin{bmatrix}1&t\\0&1\end{bmatrix}$. The polynomial factor $t$ is the signature of a defective eigenvalue — solutions grow like $t e^{\lambda t}$, not pure exponentials.

## Traps

- **Jordan form is not unique in ordering.** Blocks can be permuted; the multiset of block sizes is what's invariant.
- **Numerically unstable.** Small perturbations split Jordan blocks into distinct eigenvalues, so Jordan form is a theoretical tool, not a computation you'd trust in floating point.

## Connections

- [[Similar Matrices]] — similarity classes are exactly Jordan-form classes (same lecture)
- [[Matrix Exponential]] — $e^{Jt}$ computable in closed form (cluster 20)
- [[Diagonalisation]] — diagonalisable case is Jordan with all $1\times1$ blocks (cluster 17)

**Up:** [[23 Similar Matrices and Jordan Form_Index]] · [[Maths]]

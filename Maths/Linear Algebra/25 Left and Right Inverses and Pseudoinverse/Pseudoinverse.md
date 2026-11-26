## Definition

The **Moore–Penrose pseudoinverse** $A^+$ of an $m\times n$ matrix $A$ (rank $r$, SVD $A = U\Sigma V^T$) is:

$$A^+ = V\Sigma^+ U^T$$

where $\Sigma^+$ replaces each nonzero $\sigma_i$ with $1/\sigma_i$ and transposes shape. Key properties:
- $A A^+ = P_{C(A)}$ (projection onto column space), $A^+ A = P_{C(A^T)}$ (projection onto row space).
- $\hat{\mathbf{x}} = A^+\mathbf{b}$ is the **least-squares, minimum-norm** solution of $A\mathbf{x} = \mathbf{b}$.
- If $A$ has full column rank: $A^+ = (A^TA)^{-1}A^T$ (left inverse). If full row rank: $A^+ = A^T(AA^T)^{-1}$ (right inverse). If square invertible: $A^+ = A^{-1}$.

## The Intuition

When $A\mathbf{x} = \mathbf{b}$ has no exact solution, $A^+\mathbf{b}$ gives $\hat{\mathbf{x}}$ minimising $\|A\mathbf{x}-\mathbf{b}\|$. Among all such least-squares solutions, $A^+\mathbf{b}$ has the smallest $\|\mathbf{x}\|$. It's the canonical "best answer" — unique, well-defined for every matrix, and reduces to the ordinary inverse when one exists.

## Worked Examples

**Example 1 — rank-1 matrix.** $A = \begin{bmatrix}1&2\\2&4\end{bmatrix}$. Columns are $(1,2)$ and $(2,4) = 2(1,2)$, so rank 1. $A^TA = \begin{bmatrix}5&10\\10&20\end{bmatrix}$ has eigenvalues $25, 0$, so $\sigma_1 = 5$, $\mathbf{v}_1 = (1,2)/\sqrt5$, $\mathbf{u}_1 = A\mathbf{v}_1/\sigma_1 = (1,2)/\sqrt5$. Then $A^+ = \tfrac15\mathbf{v}_1\mathbf{u}_1^T = \tfrac1{25}\begin{bmatrix}1&2\\2&4\end{bmatrix} = A^T/25$. Check: $A^+A = \tfrac1{25}\begin{bmatrix}5&10\\10&20\end{bmatrix} = \tfrac15\begin{bmatrix}1&2\\2&4\end{bmatrix} = P_{C(A^T)}$ ✓.

**Example 2 — minimum norm.** $A = [1\;\; 1]$, $\mathbf{b} = [3]$. Solutions to $x_1+x_2 = 3$ form a line. $A^+ = A^T(AA^T)^{-1} = \begin{bmatrix}1\\1\end{bmatrix}\cdot\tfrac12 = (0.5, 0.5)$. So $\hat{\mathbf{x}} = A^+\mathbf{b} = (1.5, 1.5)$ — the closest solution to the origin, splitting $\mathbf{b}$ evenly.

## Traps

- **Not a two-sided inverse.** $A^+A$ and $AA^+$ are projections, not $I$ (unless $A$ square invertible). Don't cancel $A^+$ and $A$ freely.
- **Minimum norm matters.** The pseudoinverse solution is specifically the minimum-norm least-squares solution — other least-squares solutions differ by vectors in $N(A)$.

## Connections

- [[Left and Right Inverses]] — pseudoinverse specialises to them in full-rank cases (same lecture)
- [[Singular Value Decomposition]] — $A^+$ computed directly from $\Sigma^+$ (cluster 19)
- [[Projections]] — $A^+\mathbf{b}$ is the least-squares solution (cluster 13)

**Up:** [[25 Left and Right Inverses and Pseudoinverse_Index]] · [[Maths]]

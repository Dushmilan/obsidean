## Definition

The **projection matrix** onto the column space of $A$ (independent columns) is:

$$P = A(A^TA)^{-1}A^T$$

$P\mathbf{b}$ is the closest point in $C(A)$ to $\mathbf{b}$ — the vector least squares actually fits. Two algebraic fingerprints: $P^2 = P$ (projecting twice changes nothing) and $P^T = P$ (symmetric).

## The Intuition

Sunlight falling straight down onto a tilted table: every object ($\mathbf{b}$) casts a shadow ($P\mathbf{b}$) on the tabletop ($C(A)$), and the light ray (the error $\mathbf{e} = \mathbf{b} - P\mathbf{b}$) strikes the table at exactly 90°. Least squares isn't "approximating" — it's finding the shadow, and the normal equations $A^TA\hat{\mathbf{x}} = A^T\mathbf{b}$ are just the perpendicularity condition $\mathbf{e} \perp C(A)$ written in algebra.

## Why this matrix

$\hat{\mathbf{x}}$ minimises $|A\mathbf{x} - \mathbf{b}|^2$. Setting the gradient to zero gives the normal equations $A^TA\hat{\mathbf{x}} = A^T\mathbf{b}$, so $\hat{\mathbf{x}} = (A^TA)^{-1}A^T\mathbf{b}$ and the fitted vector is $A\hat{\mathbf{x}} = P\mathbf{b}$. Rank check: $\mathrm{rank}(P) = \mathrm{rank}(A) = $ number of columns — $P$ keeps exactly the subspace dimensions and kills everything orthogonal to them ($P\mathbf{e} = 0$).

Special case worth memorising — projection onto a **line** through $\mathbf{a}$:

$$P = \frac{\mathbf{a}\mathbf{a}^T}{\mathbf{a}^T\mathbf{a}}$$

(rank 1, and the formula above collapses to it when $A$ is a single column).

## Worked Examples

**Example 1 — shadow on a line.** Project $\mathbf{b} = \begin{bmatrix}1\\2\\2\end{bmatrix}$ onto $\mathbf{a} = \begin{bmatrix}1\\1\\1\end{bmatrix}$: $\mathbf{a}^T\mathbf{b} = 5$, $\mathbf{a}^T\mathbf{a} = 3$, so $P\mathbf{b} = \frac{5}{3}(1,1,1)$. Error $\mathbf{e} = (-\tfrac{2}{3}, \tfrac{1}{3}, \tfrac{1}{3})$ — check $\mathbf{a}^T\mathbf{e} = 0$ ✓, perpendicular as promised.

**Example 2 — $P^2 = P$ in one line.** $P^2 = A(A^TA)^{-1}\underbrace{A^TA(A^TA)^{-1}}_{I}A^T = P$. The middle collapses because $A^TA$ cancels its own inverse — idempotence falls out of the construction, not as an extra assumption.

**Example 3 — fitting a line, least squares style.** Points $(1,1), (2,3), (3,3)$: $A = \begin{bmatrix}1&1\\1&2\\1&3\end{bmatrix}$, $\mathbf{b} = (1,3,3)$. $A^TA = \begin{bmatrix}3&6\\6&14\end{bmatrix}$, $A^T\mathbf{b} = (7,16)$, so $\hat{\mathbf{x}} = (A^TA)^{-1}A^T\mathbf{b} = (\tfrac{1}{3}, 1)$: best line $y = \tfrac{1}{3} + x$. $P\mathbf{b}$ would give the three fitted values directly.

**Key insight:** $P$ separates the geometry (which subspace) from the coordinates (which $\hat{\mathbf{x}}$) — and $I - P$ is the projection onto the orthogonal complement, the "leftover" projector. [Orthogonal complements live here: Orthogonal-Complements]

## Connections

- [[Gram Schmidt and QR]] — orthonormalise first and $P$ becomes $QQ^T$; no inverse needed
- [[Projections]] · [[Least Squares]] — the L15 station of this same line (cluster 13)


**Up:** [[15 Projection Matrices Gram Schmidt_Index]] · [[Maths]]

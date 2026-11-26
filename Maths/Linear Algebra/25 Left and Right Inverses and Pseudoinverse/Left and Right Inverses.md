## Definition

For an $m\times n$ matrix $A$ of rank $r$:
- **Left inverse:** $A_L A = I_n$, exists iff $r = n$ (full column rank, independent columns). Then $A_L A = I$ and $A_L = (A^T A)^{-1}A^T$.
- **Right inverse:** $A A_R = I_m$, exists iff $r = m$ (full row rank, independent rows). Then $A A_R = I$ and $A_R = A^T(A A^T)^{-1}$.
- **Two-sided inverse:** exists only if $r = m = n$ (square, invertible). Left and right inverses coincide then.

## The Intuition

Full column rank means $A\mathbf{x} = \mathbf{b}$ has at most one solution — you can "undo" $A$ on its column space, giving a left inverse. Full row rank means $A\mathbf{x} = \mathbf{b}$ is always solvable — you can pick one of many preimages, giving a right inverse. Neither is unique when $A$ isn't square; there are infinitely many left/right inverses in general.

## Worked Examples

**Example 1 — tall matrix, left inverse.** $A = \begin{bmatrix}1&0\\0&1\\1&1\end{bmatrix}$ ($3\times2$, rank 2, full column). $A^T A = \begin{bmatrix}2&1\\1&2\end{bmatrix}$, $(A^TA)^{-1} = \frac13\begin{bmatrix}2&-1\\-1&2\end{bmatrix}$. Left inverse $A_L = (A^TA)^{-1}A^T = \frac13\begin{bmatrix}1&-1&1\\-1&2&-1\end{bmatrix}$, and $A_L A = I_2$.

**Example 2 — wide matrix, right inverse.** $A = \begin{bmatrix}1&0&1\end{bmatrix}$ ($1\times3$, rank 1, full row). Right inverse $A_R = A^T(AA^T)^{-1} = \begin{bmatrix}1\\0\\1\end{bmatrix}\cdot\frac12 = \begin{bmatrix}1/2\\0\\1/2\end{bmatrix}$, and $A A_R = [1] = I_1$. Infinitely many right inverses exist (any $\begin{bmatrix}c\\d\\1-c-d\end{bmatrix}$ works).

## Traps

- **$A A_L \ne I$ generally.** A left inverse undoes $A$ on $C(A)$ only: $A A_L$ is the projection onto $C(A)$, not $I_m$ (unless $m = n$).
- **Non-uniqueness.** For rectangular full-rank matrices, left/right inverses are not unique — $(A^TA)^{-1}A^T$ is *one* left inverse (the one giving minimum-norm solutions).

## Connections

- [[Pseudoinverse]] — the unique best left/right inverse, minimum norm (same lecture)
- [[Projections]] — $A A_L = P_{C(A)}$, the projection onto the column space (cluster 13)
- [[Singular Value Decomposition]] — $A^+ = V\Sigma^+ U^T$ is the pseudoinverse from the SVD (cluster 19)

**Up:** [[25 Left and Right Inverses and Pseudoinverse_Index]] · [[Maths]]

## Definition

A symmetric matrix is **positive definite** if it assigns positive "energy" to every non-zero direction:

$$\mathbf{x}^TA\mathbf{x} > 0 \quad \forall\, \mathbf{x} \ne 0 \qquad (\succeq 0 \text{ with } \ge \text{ gives positive *semi*definite})$$

Four equivalent tests (use whichever is cheapest):

1. **Eigenvalues**: all $\lambda_i > 0$.
2. **Pivots**: elimination needs no row swaps and all pivots $> 0$.
3. **Leading principal minors**: $\det A_1 > 0, \det A_2 > 0, \dots, \det A > 0$ (top-left $k\times k$ corners).
4. **Factorisation**: $A = R^TR$ with independent columns (Cholesky $A = LL^T$).

## The Intuition

Positive definiteness means the bowl opens upward in *every* direction: $f(\mathbf{x}) = \tfrac{1}{2}\mathbf{x}^TA\mathbf{x} - \mathbf{b}^T\mathbf{x}$ has exactly one critical point and it is the global minimum. The eigenvalues are the bowl's steepness along each principal axis — all positive, all uphill away from the bottom. One zero eigenvalue ($\succeq$, semidefinite): a flat valley direction, infinitely many minima. One negative: a saddle, and minimisers slide off to infinity. Optimisation, mechanics (stable equilibria), and statistics (valid covariances) all run on this classification.

## Why $A^TA$ is always semidefinite

$$\mathbf{x}^T(A^TA)\mathbf{x} = (A\mathbf{x})^T(A\mathbf{x}) = |A\mathbf{x}|^2 \ge 0$$

— always. Positive definite iff $A$ has independent columns (so $A\mathbf{x} \ne 0$ for $\mathbf{x} \ne 0$). This is why the normal equations $A^TA\hat{\mathbf{x}} = A^T\mathbf{b}$ always minimise (never maximise): least squares sits in a semidefinite bowl. And $A^TA$'s eigenvalues are the squared singular values — the bridge to [[Singular Value Decomposition]].

## Worked Examples

**Example 1 — test all four ways.** $A = \begin{bmatrix}4&2\\2&3\end{bmatrix}$. Minors: $4 > 0$, $\det = 12 - 4 = 8 > 0$ ✓. Pivots: $4$, then $3 - 2\cdot\frac{2}{4} = 2 > 0$ ✓. Eigenvalues: $\lambda = \frac{7\pm\sqrt{49-32}}{2} = \frac{7\pm\sqrt{17}}{2} \approx 5.56, 1.44$, both $> 0$ ✓. Cholesky exists ✓. Positive definite four times over.

**Example 2 — one failure mode each.** $\begin{bmatrix}0&1\\1&0\end{bmatrix}$: eigenvalues $1, -1$ → indefinite (saddle $f = 2xy$). $\begin{bmatrix}1&2\\2&4\end{bmatrix}$: det $0$ → semidefinite (valley along $(2,-1)$). $\begin{bmatrix}-2&0\\0&-3\end{bmatrix}$: negative definite (bowl upside down — maximiser, not minimiser).

**Example 3 — minima via completing the square.** $f(x,y) = 2x^2 + 2xy + 3y^2 - 4x$: matrix $\begin{bmatrix}2&1\\1&3\end{bmatrix}$ (minors $2 > 0$, det $5 > 0$ → PD → unique minimum). $\nabla f = 0$ gives $(x,y) = (1, -\tfrac{1}{3})$… check: $4x + 2y = 4$, $2x + 6y = 0$ → $x = 1$, $y = -\frac{1}{3}$ ✓. PD guaranteed this critical point is *the* minimum before solving.

**Key insight:** PD = "bowl opens upward every way", certified by eigenvalues, pivots, minors, or Cholesky — and it is the reason least squares, covariance matrices, and stable equilibria behave.

## Connections

- [[Symmetric Matrices]] — PD matrices are symmetric first; spectral theorem applies
- [[Singular Value Decomposition]] — $\sigma_i^2$ are $A^TA$'s (non-negative!) eigenvalues (cluster 19)
- [[Projection Matrices]] — $A^TA$ invertible in $P$'s formula needs independent columns, i.e. PD


**Up:** [[18 Symmetric Positive Definite_Index]] · [[Maths]]

## Definition

A **Markov matrix** (column-stochastic) has non-negative entries and every column sums to 1. $M\mathbf{x}$ maps a probability vector to another probability vector. The **steady state** is the eigenvector for $\lambda = 1$:

$$M\mathbf{x} = \mathbf{x}, \qquad \sum_i x_i = 1, \;\; x_i \ge 0$$

Every Markov matrix has $\lambda = 1$ as an eigenvalue (its columns sum to 1, so $M^T\mathbf{1} = \mathbf{1}$).

## The Intuition

Think of probabilities flowing between states. $M^k\mathbf{x}_0$ gives the distribution after $k$ steps. Since all other eigenvalues satisfy $|\lambda| < 1$, their contributions die out as $\lambda^k \to 0$, and every initial distribution flows to the steady state — the eigenvector for $\lambda = 1$. This is the PageRank idea at its core.

## Worked Examples

**Example 1 — two-state migration.** $M = \begin{bmatrix}0.8&0.3\\0.2&0.7\end{bmatrix}$. Eigenvalues $1, 0.5$. Eigenvector for $\lambda=1$: solve $(M-I)\mathbf{x}=0$ → $\begin{bmatrix}-0.2&0.3\\0.2&-0.3\end{bmatrix}\mathbf{x}=0$ → $x:y = 3:2$. Normalised: $(0.6, 0.4)$. So $60\%$ end in state 1, $40\%$ in state 2, regardless of start.

**Example 2 — convergence speed.** $M^k = S\,\mathrm{diag}(1, 0.5^k)\,S^{-1} \to $ rank-1 steady-state matrix as $k\to\infty$. The second eigenvalue $0.5$ sets the rate: error shrinks like $0.5^k$.

## Traps

- **Rows vs columns.** A column-stochastic Markov matrix acts on column vectors; a row-stochastic one acts on row vectors. The steady state is a right-eigenvector for columns, left-eigenvector for rows — don't mix them.
- **Periodicity.** If $M = \begin{bmatrix}0&1\\1&0\end{bmatrix}$ (deterministic swap), eigenvalues are $1, -1$; $(-1)^k$ never dies, so there's no convergence — the chain oscillates forever. Need aperiodicity for a unique steady state.

## Connections

- [[Fourier Series and Orthogonal Bases]] — both are about projecting onto special bases (same lecture)
- [[Diagonalisation]] — $M^k = S\Lambda^kS^{-1}$ drives the convergence (cluster 17)
- [[Singular Value Decomposition]] — steady-state computation is a dominant-eigenvector problem, related to power iteration (cluster 19)

**Up:** [[21 Markov Matrices and Fourier Series_Index]] · [[Maths]]

## Definition

$A$ is **diagonalisable** if it factorises into independent eigen-axes:

$$A = S\Lambda S^{-1}$$

where $\Lambda$ is diagonal (the eigenvalues) and $S$'s columns are the corresponding eigenvectors. The price of admission: $n$ **independent** eigenvectors for an $n\times n$ matrix.

## The Intuition

Diagonalisation is changing into the matrix's native language. In standard coordinates $A$ mixes everything; in eigen-coordinates ($S^{-1}$ translates in, $S$ translates out) it acts as $n$ independent scalings on the diagonal of $\Lambda$. Every hard operation becomes trivial there: $A^k = S\Lambda^kS^{-1}$ (power each diagonal entry), $e^{At} = Se^{\Lambda t}S^{-1}$, $A^{-1} = S\Lambda^{-1}S^{-1}$. The matrix was never complicated — you were just looking at it from the wrong angle.

## Why powers dissolve

$$A^2 = (S\Lambda S^{-1})(S\Lambda S^{-1}) = S\Lambda\underbrace{S^{-1}S}_{I}\Lambda S^{-1} = S\Lambda^2S^{-1}$$

The inner $S^{-1}S$ pairs telescope for any power. So $A^{100}\mathbf{v}$: translate to eigenbasis ($S^{-1}\mathbf{v}$), scale each component by $\lambda_i^{100}$, translate back ($S$). A thousand matrix multiplications collapse into $n$ scalar powers.

## Worked Examples

**Example 1 — Fibonacci closed form.** $F = \begin{bmatrix}1&1\\1&0\end{bmatrix} = S\Lambda S^{-1}$ with $\Lambda = \mathrm{diag}(\varphi, \psi)$. Then $F^k = S\,\mathrm{diag}(\varphi^k, \psi^k)\,S^{-1}$, and the top-right entry gives Binet's formula $F_k = (\varphi^k - \psi^k)/\sqrt{5}$. Since $|\psi| < 1$, $\psi^k \to 0$: $F_k$ is the nearest integer to $\varphi^k/\sqrt{5}$ — rounding a power of the golden ratio *is* the Fibonacci sequence.

**Example 2 — decoupling a system.** $\mathbf{u}' = A\mathbf{u}$ with diagonalisable $A$: set $\mathbf{v} = S^{-1}\mathbf{u}$ and the coupled system splits into $n$ independent scalar equations $v_i' = \lambda_i v_i$, each solved by $e^{\lambda_i t}$. Diagonalisation is separation of variables in matrix form — this is the engine inside every linear ODE solver.

**Example 3 — Markov steady state.** $M = \begin{bmatrix}0.8&0.3\\0.2&0.7\end{bmatrix}$ (columns sum to 1): eigenvalues $1, 0.5$. $M^k = S\,\mathrm{diag}(1, 0.5^k)\,S^{-1} \to$ rank-1 steady-state matrix as $0.5^k \to 0$. Every initial distribution flows to the $\lambda = 1$ eigenvector — the stationary distribution. (Full Markov theory is L24, cluster 21.)

**Key insight:** $S\Lambda S^{-1}$ isn't a party trick — it's the coordinate system in which the matrix is already diagonal, turning iteration, ODEs, and exponentials into component-wise arithmetic. [When the price can't be paid: When-Diagonalisation-Fails]

## Connections

- [[When Diagonalisation Fails]] — repeated eigenvalues without enough eigenvectors
- [[Eigenvalues and Eigenvectors]] · [[Trace Determinant and Powers]] — the ingredients (cluster 16)
- [[Symmetric Matrices]] — the family that always diagonalises, orthogonally (cluster 18)


**Up:** [[17 Diagonalisation_Index]] · [[Maths]]

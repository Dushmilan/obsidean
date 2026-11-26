## Definition

A **linear system of ODEs** has the form:

$$\mathbf{u}' = A\mathbf{u}, \qquad \mathbf{u}(0) = \mathbf{u}_0$$

where $\mathbf{u}(t)$ is a vector of $n$ unknown functions and $A$ is a constant $n\times n$ matrix. Its solution is:

$$\mathbf{u}(t) = e^{At}\mathbf{u}_0$$

## The Intuition

The system is coupled: each equation $u_i' = \sum_j a_{ij}u_j$ mixes every component. Diagonalisation changes into eigen-coordinates where the coupling disappears — $n$ independent scalar equations $v_i' = \lambda_i v_i$, each solved by $v_i(t) = e^{\lambda_i t}v_i(0)$. Then transform back with $S$. That's the whole method: diagonalise, exponentiate scalars, rotate back.

## Worked Examples

**Example 1 — two coupled tanks.** $\begin{bmatrix}x'\\y'\end{bmatrix} = \begin{bmatrix}-2&1\\1&-2\end{bmatrix}\begin{bmatrix}x\\y\end{bmatrix}$. Eigenvalues $-1, -3$ with eigenvectors $(1,1), (1,-1)$. So $x+y$ decays as $e^{-t}$ and $x-y$ decays as $e^{-3t}$: the difference equalises faster than the average.

**Example 2 — complex eigenvalues spiral.** If $A$ has $\lambda = a \pm bi$, solutions spiral: $e^{at}$ sets the radius growth, $bt$ sets the rotation. $a<0$ gives a stable spiral sink; $a>0$ an unstable spiral source.

## Practice

Solve $\mathbf{u}' = \begin{bmatrix}1&2\\2&1\end{bmatrix}\mathbf{u}$, $\mathbf{u}(0) = \begin{bmatrix}1\\0\end{bmatrix}$.

<details>
<summary>Answer</summary>
Eigenvalues $3, -1$; eigenvectors $(1,1), (1,-1)$. Decompose $\mathbf{u}_0 = \tfrac12(1,1) + \tfrac12(1,-1)$. Then $\mathbf{u}(t) = \tfrac12e^{3t}\begin{bmatrix}1\\1\end{bmatrix} + \tfrac12e^{-t}\begin{bmatrix}1\\-1\end{bmatrix} = \begin{bmatrix}\tfrac{e^{3t}+e^{-t}}{2}\\\tfrac{e^{3t}-e^{-t}}{2}\end{bmatrix}$.
</details>

## Traps

- **Don't exponentiate entries.** $e^{At}$ is not $\begin{bmatrix}e^{a_{11}t}&\cdots\end{bmatrix}$ — it's a true matrix function defined by the series (or via diagonalisation/Jordan form).
- **Non-diagonalisable matrices** still have $e^{At}$ defined by the series; use Jordan form, not $S\Lambda S^{-1}$.

## Connections

- [[Matrix Exponential]] — the object that solves the system (same lecture)
- [[Diagonalisation]] — the coordinate change that decouples the system (cluster 17)
- [[Eigenvalues and Eigenvectors]] — $\lambda_i$ control stability and oscillation (cluster 16)

**Up:** [[20 Matrix Exponential and ODEs_Index]] · [[Maths]]

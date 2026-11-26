## Definition

The **matrix exponential** extends $e^{at}$ to matrices:

$$e^{At} = I + At + \frac{(At)^2}{2!} + \frac{(At)^3}{3!} + \cdots = \sum_{k=0}^{\infty}\frac{(At)^k}{k!}$$

For a diagonalisable matrix $A = S\Lambda S^{-1}$, this collapses to $e^{At} = Se^{\Lambda t}S^{-1}$, where $e^{\Lambda t}$ is diagonal with entries $e^{\lambda_i t}$.

## The Intuition

$e^{At}$ is the matrix that plays the role of $e^{at}$ for systems. Just as $x' = ax$ solves to $x = e^{at}x_0$, the vector system $\mathbf{u}' = A\mathbf{u}$ solves to $\mathbf{u} = e^{At}\mathbf{u}(0)$. The series always converges (dominated by $e^{\|A\|t}$), so $e^{At}$ is defined for every square matrix.

## Worked Examples

**Example 1 — decoupled diagonal case.** If $A = \begin{bmatrix}\lambda_1&0\\0&\lambda_2\end{bmatrix}$ is already diagonal, then $e^{At} = \begin{bmatrix}e^{\lambda_1 t}&0\\0&e^{\lambda_2 t}\end{bmatrix}$. Each component evolves independently: $u_i(t) = e^{\lambda_i t}u_i(0)$.

**Example 2 — via diagonalisation.** For $A = S\Lambda S^{-1}$, $A^k = S\Lambda^kS^{-1}$, so:

$$e^{At} = S\left(\sum_k\frac{(\Lambda t)^k}{k!}\right)S^{-1} = S\,e^{\Lambda t}\,S^{-1}$$

Compute once in eigen-coordinates, then transform back. That's why diagonalisation is the engine behind solving linear ODE systems.

## Stability

The sign of $\mathrm{Re}(\lambda_i)$ decides the long-term behavior:
- All $\mathrm{Re}(\lambda_i) < 0$: $\mathbf{u}(t) \to 0$ (stable, decaying).
- Any $\mathrm{Re}(\lambda_i) > 0$: solutions blow up (unstable).
- Purely imaginary $\lambda_i$: oscillation, no decay.

## Connections

- [[Systems of Differential Equations]] — applying $e^{At}$ to coupled systems (same lecture)
- [[Diagonalisation]] — $A = S\Lambda S^{-1}$ makes $e^{At}$ computable (cluster 17)
- [[Eigenvalues and Eigenvectors]] — $\lambda_i$ set the growth rates (cluster 16)

**Up:** [[20 Matrix Exponential and ODEs_Index]] · [[Maths]]

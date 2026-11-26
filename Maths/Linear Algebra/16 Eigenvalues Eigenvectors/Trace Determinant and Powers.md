## Definition

Two global scalars hide the whole eigenvalue list in plain sight:

$$\mathrm{tr}(A) = a_{11} + \cdots + a_{nn} = \lambda_1 + \cdots + \lambda_n \qquad\qquad \det(A) = \lambda_1 \cdots \lambda_n$$

And powers come free along eigenvectors: if $A\mathbf{x} = \lambda\mathbf{x}$ then $A^k\mathbf{x} = \lambda^k\mathbf{x}$ — applying $A$ $k$ times stretches $k$ times over.

## The Intuition

Trace and determinant are the eigenvalue multiset's **ID card**: sum on one side, product on the other. They let you sanity-check eigenvalue computations instantly (found $\lambda = 4, 2$ for a matrix with trace 6, det 8? consistent — see Example 1 of [[Eigenvalues and Eigenvectors]]) and, more importantly, they govern *behaviour*: $|\lambda| > 1$ means growth under iteration, $|\lambda| < 1$ decay, $|\lambda| = 1$ steady state. Markov chains, population models, PageRank — all eigenvalue-size stories.

## The power story

If $\mathbf{v} = c_1\mathbf{x}_1 + \cdots + c_n\mathbf{x}_n$ in an eigenbasis:

$$A^k\mathbf{v} = c_1\lambda_1^k\mathbf{x}_1 + \cdots + c_n\lambda_n^k\mathbf{x}_n$$

As $k \to \infty$, the term with the **largest $|\lambda|$ dominates** — every iteration amplifies the winner and crushes the rest. This is why the power method finds dominant eigenvectors, why unstable systems blow up along one mode, and why Markov matrices ($\lambda_1 = 1$, rest $< 1$) settle to a steady state: $A^k\mathbf{v} \to c_1\mathbf{x}_1$.

## Worked Examples

**Example 1 — Fibonacci from eigenvalues.** $F = \begin{bmatrix}1&1\\1&0\end{bmatrix}$ advances $(F_{k+1}, F_k)$. Eigenvalues: $\lambda = \frac{1\pm\sqrt{5}}{2}$ ($\varphi \approx 1.618$, $\psi \approx -0.618$). Trace $1 = \varphi + \psi$ ✓, det $-1 = \varphi\psi$ ✓. Since $|\varphi| > 1 > |\psi|$, $F^k$ grows like $\varphi^k$ — the golden ratio emerges from a $2\times2$ determinant. (Full decoupling: [[Diagonalisation]].)

**Example 2 — stability read-off.** Iteration $\mathbf{u}_{k+1} = A\mathbf{u}_k$ with eigenvalues $0.9, 0.5, 1.2$: the $1.2$ mode explodes, so the system is unstable — no simulation needed. Shrink it below 1 (damping, feedback) and all modes decay to zero. Control theory is eigenvalue placement wearing a trench coat.

**Example 3 — singular check via product.** Eigenvalues $3, 0, -2$: product $0$ → $\det = 0$ → singular, and the zero-eigenvalue eigenvector spans the nullspace. One product replaces a full elimination when you already know the spectrum.

**Key insight:** trace and determinant compress the spectrum into two checkable numbers, and $\lambda^k$ scaling turns "what happens after 1000 steps" into arithmetic — eigenvalues are dynamics, not just algebra.

## Connections

- [[Eigenvalues and Eigenvectors]] — where the $\lambda$'s come from
- [[Diagonalisation]] — $A^k = S\Lambda^kS^{-1}$ makes the power story exact (cluster 17)
- [[Symmetric Matrices]] — real spectrum guaranteed, so all of this stays real (cluster 18)


**Up:** [[16 Eigenvalues Eigenvectors_Index]] · [[Maths]]

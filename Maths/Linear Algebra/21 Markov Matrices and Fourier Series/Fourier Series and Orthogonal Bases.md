## Definition

A **Fourier series** expands a $2\pi$-periodic function $f(x)$ in the orthonormal basis $\{1, \cos x, \sin x, \cos 2x, \sin 2x, \dots\}$:

$$f(x) = \frac{a_0}{2} + \sum_{n=1}^{\infty}\left(a_n\cos nx + b_n\sin nx\right)$$

The coefficients are inner products (projections):

$$a_n = \frac{1}{\pi}\int_{-\pi}^{\pi}f(x)\cos nx\,dx, \qquad b_n = \frac{1}{\pi}\int_{-\pi}^{\pi}f(x)\sin nx\,dx$$

## The Intuition

Fourier is linear algebra in function space. The basis functions are orthogonal under the inner product $\langle f,g\rangle = \int f g$, so finding coefficients is exactly projection — the same geometry as projecting a vector onto an orthonormal set of vectors. $L^2$ convergence is the function-space version of least squares.

## Worked Examples

**Example 1 — square wave.** The odd square wave $f(x) = 1$ for $0<x<\pi$, $-1$ for $-\pi<x<0$ has only sine terms:

$$f(x) = \frac{4}{\pi}\left(\sin x + \frac{\sin 3x}{3} + \frac{\sin 5x}{5} + \cdots\right)$$

At the jump $x = 0$, the series converges to the midpoint $0$ (Gibbs phenomenon overshoots near the edge).

**Example 2 — energy (Parseval).** $\frac{1}{2\pi}\int_{-\pi}^{\pi}|f(x)|^2dx = \frac{a_0^2}{2} + \frac12\sum(a_n^2+b_n^2)$: total energy equals the sum of squared coefficients — exactly $\|\mathbf{v}\|^2 = \sum c_i^2$ in an orthonormal basis.

## Traps

- **Basis is infinite.** Unlike $\mathbb{R}^n$, you generally need infinitely many terms; truncate for approximation, accepting error.
- **Odd/even shortcuts.** Even functions use only cosines ($b_n=0$); odd functions only sines ($a_n=0$). Don't compute both halves.

## Connections

- [[Markov Matrices]] — both are eigenproblems in special bases (same lecture)
- [[Projections]] — Fourier coefficients are projections onto an orthonormal basis (cluster 13)
- [[Singular Value Decomposition]] — orthogonal bases and singular values generalise Fourier to matrices (cluster 19)

**Up:** [[21 Markov Matrices and Fourier Series_Index]] · [[Maths]]

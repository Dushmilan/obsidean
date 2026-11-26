## Definition

For complex matrices, transpose alone is not enough. Use the **conjugate transpose** $A^* = \overline{A}^T$:
- **Hermitian:** $A^* = A$ (complex analogue of symmetric; real eigenvalues, orthogonal eigenvectors).
- **Unitary:** $U^*U = I$ (complex analogue of orthogonal; columns orthonormal, $U^{-1} = U^*$).
- **Complex inner product:** $\langle\mathbf{x},\mathbf{y}\rangle = \mathbf{y}^*\mathbf{x}$.

The **spectral theorem** extends: every Hermitian $A$ unitarily diagonalises as $A = U\Lambda U^*$ with real $\Lambda$.

## The Intuition

The conjugate sign is the price of working over $\mathbb{C}$. Without it, $\langle\mathbf{x},\mathbf{x}\rangle = \mathbf{x}^T\mathbf{x}$ could be zero or negative for nonzero complex $\mathbf{x}$; with conjugation, $\mathbf{x}^*\mathbf{x} = \sum|x_i|^2 > 0$, restoring length and orthogonality. Unitary matrices preserve this length — they're rotations of complex space.

## Worked Examples

**Example 1 — Hermitian matrix.** $A = \begin{bmatrix}2&1-i\\1+i&3\end{bmatrix}$ is Hermitian ($A^* = A$). Its eigenvalues are real; eigenvectors are orthogonal under $\mathbf{x}^*\mathbf{y} = 0$.

**Example 2 — Fourier matrix.** The DFT matrix $F_n$ with entries $\omega^{jk}$, $\omega = e^{-2\pi i/n}$, is unitary up to scaling: $F_n^*F_n = nI$. So $\frac{1}{\sqrt{n}}F_n$ is unitary — the change-of-basis matrix from time samples to frequency coefficients preserves energy.

## Traps

- **$A^T \ne A^*$.** For complex $A$, the adjoint is the conjugate transpose. Writing $A^T = A$ for a "symmetric" complex matrix loses real eigenvalues and orthogonal eigenvectors.
- **Inner product convention.** Some texts define $\langle\mathbf{x},\mathbf{y}\rangle = \mathbf{x}^*\mathbf{y}$ (conjugate-linear in the second argument). Pick one and stay consistent — it flips which side gets conjugated.

## Connections

- [[Fast Fourier Transform]] — the DFT matrix is unitary; the FFT factors it (same lecture)
- [[Symmetric Matrices]] — Hermitian is the complex analogue of symmetric (cluster 18)
- [[Orthogonal Vectors and Subspaces]] — unitary matrices preserve the complex inner product (cluster 12)

**Up:** [[22 Complex Matrices and FFT_Index]] · [[Maths]]

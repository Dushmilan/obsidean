# Theorem Catalog — Linear Algebra (L16–L35)

| # | Theorem | Statement | Lecture |
|---|---------|-----------|---------|
| T1 | Spectral Theorem (Symmetric) | Real symmetric $A$ has real eigenvalues, orthonormal eigenvector basis, $A = Q\Lambda Q^T$. | L25/L27 |
| T2 | Positive Definite Tests | For symmetric $A$: all $\lambda_i>0$ ⇔ all pivots $>0$ ⇔ leading principal minors $>0$ ⇔ $A = R^TR$. | L25/L27 |
| T3 | Diagonalisation Criterion | $A$ diagonalisable ⇔ $n$ independent eigenvectors; distinct $\lambda$ ⇒ diagonalisable; defective if geometric < algebraic multiplicity. | L22 |
| T4 | Jordan Form | Every $A$ similar to a Jordan matrix $J = \mathrm{diag}(J_k(\lambda))$; number of $\lambda$-blocks = geometric multiplicity. | L28 |
| T5 | Matrix Exponential | $e^{At} = \sum (At)^k/k!$; if $A = S\Lambda S^{-1}$ then $e^{At} = S e^{\Lambda t} S^{-1}$; solves $\mathbf{u}' = A\mathbf{u}$. | L23 |
| T6 | Markov Convergence | Column-stochastic $M$ has $\lambda=1$; all other $|\lambda|<1$ (if regular) ⇒ $M^k \to $ rank-1 steady-state matrix. | L24 |
| T7 | Fourier / Parseval | Orthonormal basis expansion; $\|f\|^2 = \sum |c_n|^2$ in $L^2$. | L24 |
| T8 | Unitary / Hermitian | $U^*U=I$ preserves complex inner product; Hermitian $A=A^*$ has real spectrum and unitary diagonalisation. | L26 |
| T9 | FFT | DFT matrix $F_N$ unitary up to $\sqrt N$; FFT computes in $O(N\log N)$ via dyadic factorisation. | L26 |
| T10 | Similarity Invariants | Similar matrices share eigenvalues, det, trace, rank, Jordan form. | L28 |
| T11 | Change of Basis | New matrix $A' = P^{-1}AP$; linear map is basis-independent. | L30/L31 |
| T12 | Left/Right Inverse | Left inverse exists iff $r=n$ ($A_L = (A^TA)^{-1}A^T$); right inverse iff $r=m$ ($A_R = A^T(AA^T)^{-1}$). | L32 |
| T13 | Pseudoinverse | $A^+ = V\Sigma^+U^T$; $A^+\mathbf{b}$ = least-squares, minimum-norm solution; reduces to $A^{-1}$ if invertible. | L32 |
| T14 | Eckart–Young | Best rank-$k$ approximation $A_k = \sum_{i=1}^k\sigma_i\mathbf{u}_i\mathbf{v}_i^T$; error $\sum_{i>k}\sigma_i^2$. | SVD |

---

**Up:** [[Reference_Index]] · [[Maths]]

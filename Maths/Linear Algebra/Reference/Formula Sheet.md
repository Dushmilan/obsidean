---
date: 2026-07-21
type: reference
tags: [linear-algebra, strang, formula-sheet]
---

# Formula Sheet — Linear Algebra (L1–L35)

## Notation

| Symbol | Meaning |
|--------|---------|
| $A$ | $m \times n$ matrix |
| $\mathbf{x}$, $\mathbf{b}$, $\mathbf{y}$ | column vectors |
| $A^T$ | transpose |
| $A^{-1}$ | inverse |
| $r$ | rank of $A$ |
| $N(A)$ | nullspace of $A$ |
| $C(A)$ | column space of $A$ |
| $P$ | projection matrix |

## Fundamental Identities

| Identity |
|----------|
| $A\mathbf{x} = \mathbf{b}$ |
| $A = LU$ |
| $A = LDU$ |
| $PA = LU$ |
| $A^T A$ symmetric (always) |
| $P^T P = I \Rightarrow P^T = P^{-1}$ |
| $(AB)^{-1} = B^{-1} A^{-1}$ |
| $(AB)^T = B^T A^T$ |

## Four Subspaces

| Subspace | $\mathbb{R}^?$ | Dim |
|----------|-----|-----|
| $C(A)$ | $\mathbb{R}^m$ | $r$ |
| $N(A)$ | $\mathbb{R}^n$ | $n-r$ |
| $C(A^T)$ | $\mathbb{R}^n$ | $r$ |
| $N(A^T)$ | $\mathbb{R}^m$ | $m-r$ |

$N(A) \perp C(A^T)$ in $\mathbb{R}^n$. $N(A^T) \perp C(A)$ in $\mathbb{R}^m$.

## Rank Cases

| Case | $r$ | Solutions |
|------|-----|-----------|
| $m = n$, $r = m = n$ | full | unique |
| $r = n < m$ | full column | 0 or 1 |
| $r = m < n$ | full row | $\infty$ |
| $r < m$, $r < n$ | defect | 0 or $\infty$ |

## Solution Structure

For non-defective $A\mathbf{x} = \mathbf{b}$:
$$\mathbf{x} = \mathbf{x}_p + c_1\mathbf{x}_{s1} + \dots + c_{n-r}\mathbf{x}_{s(n-r)}$$

## Projection

| Formula |
|---------|
| $\hat{x} = \dfrac{\mathbf{a}^T\mathbf{b}}{\mathbf{a}^T\mathbf{a}}$ |
| $P_\text{line} = \dfrac{\mathbf{a}\mathbf{a}^T}{\mathbf{a}^T\mathbf{a}}$ |
| $A^T A \hat{\mathbf{x}} = A^T\mathbf{b}$ (Normal Eqns) |
| $P_{C(A)} = A(A^T A)^{-1} A^T$ |

## Properties of $P$

- $P^T = P$ (symmetric)
- $P^2 = P$ (idempotent)

## Orthogonality

- $\mathbf{x} \perp \mathbf{y} \iff \mathbf{x}^T\mathbf{y} = 0$
- $\Vert\mathbf{x}\Vert^2 = \mathbf{x}^T\mathbf{x}$

## Rank-1 Factorisation

$$A \text{ rank 1} \iff A = \mathbf{u}\mathbf{v}^T$$

## Determinants (L18–L20)

| Result | Formula |
|--------|---------|
| Identity / swap / scale | $\det I = 1$ · row swap flips sign · scaling one row by $k$ scales $\det$ by $k$ |
| Elimination-safe | Adding $\lambda\,\text{row}_i$ to $\text{row}_j$ leaves $\det$ unchanged |
| Triangular | $\det T = t_{11}t_{22}\cdots t_{nn}$ (product of diagonal = product of pivots, sign-corrected for swaps) |
| Singularity | $\det A = 0 \iff A$ singular |
| Product / inverse / transpose | $\det(AB) = \det A\cdot\det B$ · $\det(A^{-1}) = 1/\det A$ · $\det A^T = \det A$ |
| 2×2 base case | $\begin{vmatrix}a&b\\ c&d\end{vmatrix} = ad-bc$ |
| Cofactor expansion | $\det A = \sum_j a_{ij}C_{ij}$, $C_{ij} = (-1)^{i+j}M_{ij}$ (any row or column) |
| Explicit inverse | $A^{-1} = C^T/\det A$ |
| Cramer's rule | $x_j = \det B_j/\det A$ ($B_j$ = $A$ with column $j$ replaced by $\mathbf{b}$) |
| Volume | $\|\det A\|$ = area (2D) / volume (3D) of the box spanned by rows |

## Gram-Schmidt & QR (L16–L17)

$$\mathbf{v}_k = \mathbf{a}_k - \sum_{j<k}(\mathbf{q}_j^T\mathbf{a}_k)\mathbf{q}_j, \qquad \mathbf{q}_k = \mathbf{v}_k/\|\mathbf{v}_k\|$$

$$A = QR, \qquad Q^TQ = I,\;\; R \text{ upper triangular}$$

- $R$'s diagonal holds the norms $\|\mathbf{v}_k\|$; a zero diagonal entry means $\mathbf{a}_k$ was dependent.
- Least squares via QR: $R\hat{\mathbf{x}} = Q^T\mathbf{b}$ (back-substitution, no $(A^TA)^{-1}$).
- Orthonormal projection: $P = QQ^T$.

## Projection Matrices

| Projection | Formula |
|------------|---------|
| Onto line through $\mathbf{a}$ | $P = \mathbf{a}\mathbf{a}^T/\mathbf{a}^T\mathbf{a}$ |
| Onto $C(A)$ (independent columns) | $P = A(A^TA)^{-1}A^T$ |
| Fingerprints | $P^2 = P$ (idempotent) · $P^T = P$ (symmetric) · $\mathrm{rank}(P) = \mathrm{rank}(A)$ |
| Leftover projector | $I - P$ projects onto the orthogonal complement |

## Eigenvalues & Powers (L21)

$$A\mathbf{x} = \lambda\mathbf{x}\;(\mathbf{x}\ne0), \qquad \det(A - \lambda I) = 0 \text{ (characteristic equation)}$$

| Result | Formula |
|--------|---------|
| Trace / determinant | $\mathrm{tr}(A) = \sum a_{ii} = \sum \lambda_i$ · $\det(A) = \prod \lambda_i$ |
| Triangular shortcut | Eigenvalues sit on the diagonal |
| Singularity | $0$ is an eigenvalue $\iff A$ singular |
| Powers on eigenvectors | $A^k\mathbf{x} = \lambda^k\mathbf{x}$ |
| Eigenbasis expansion | $A^k\mathbf{v} = \sum c_i\lambda_i^k\mathbf{x}_i$ — largest $\|\lambda\|$ dominates as $k\to\infty$ |

## Diagonalisation (L22)

$$A = S\Lambda S^{-1} \quad \text{(needs $n$ independent eigenvectors)}$$

- $A^k = S\Lambda^kS^{-1}$ · $A^{-1} = S\Lambda^{-1}S^{-1}$ · $e^{At} = Se^{\Lambda t}S^{-1}$.
- Distinct eigenvalues $\Rightarrow$ diagonalisable. Symmetric $\Rightarrow$ always diagonalisable.
- Repeated $\lambda$ is only a suspect: check $\dim N(A - \lambda I)$ = algebraic multiplicity?
- Defective example: $\begin{bmatrix}2&1\\0&2\end{bmatrix}$ — double $\lambda=2$, one eigenvector, no $S$.

## Symmetric & Positive Definite (L25, L27)

Spectral theorem ($A^T = A$): eigenvalues real, distinct-eigenvalue eigenvectors orthogonal, $A = Q\Lambda Q^T$ with $Q^TQ = I$.

Positive definite ($\mathbf{x}^TA\mathbf{x} > 0\;\forall\,\mathbf{x}\ne0$) — four equivalent tests:

1. All $\lambda_i > 0$.
2. Elimination needs no swaps, all pivots $> 0$.
3. Leading principal minors all $> 0$.
4. $A = R^TR$ (Cholesky $A = LL^T$).

Always semidefinite: $\mathbf{x}^T(A^TA)\mathbf{x} = \|A\mathbf{x}\|^2 \ge 0$ (PD iff $A$ has independent columns).

## SVD (every $m\times n$ $A$)

$$A = U\Sigma V^T, \qquad \sigma_1 \ge \sigma_2 \ge \cdots \ge \sigma_r > 0$$

- $U$ = eigenvectors of $AA^T$, $V$ = eigenvectors of $A^TA$, $\sigma_i^2$ = shared non-zero eigenvalues, $r = \mathrm{rank}(A)$.
- Rank-one expansion: $A = \sum_{i=1}^{r}\sigma_i\mathbf{u}_i\mathbf{v}_i^T$.
- Pseudoinverse: $A^+ = V\Sigma^+U^T$; $\hat{\mathbf{x}} = A^+\mathbf{b}$ = least-squares, minimum-norm solution.
- Best rank-$k$ (Eckart–Young): $A_k = \sum_{i=1}^{k}\sigma_i\mathbf{u}_i\mathbf{v}_i^T$, error $\|A-A_k\|_F^2 = \sigma_{k+1}^2+\cdots+\sigma_r^2$.
- PCA: principal directions = $\mathbf{v}_i$ of centred data; variances $\sigma_i^2/(n-1)$.
- Norms / rank: $\|A\|_2 = \sigma_1$ · $\|A\|_F = \sqrt{\sum\sigma_i^2}$ · $\mathrm{rank} = \#\{\sigma_i > \mathrm{tol}\}$.

## Quiz 1 Synthesis (L13)

For square $A$, all equivalent: invertible $\iff$ $r = n$ $\iff$ $N(A) = \{0\}$ $\iff$ independent columns $\iff$ columns span $\mathbb{R}^n$. Rectangular split: full column rank ($r=n$) gives independence + $A^TA$ invertible + at most one solution; full row rank ($r=m$) gives a solution for every $\mathbf{b}$.

## Matrix Exponential & ODEs (L23)

$$e^{At} = \sum_{k=0}^{\infty}\frac{(At)^k}{k!}, \qquad A = S\Lambda S^{-1} \Rightarrow e^{At} = Se^{\Lambda t}S^{-1}$$

$\mathbf{u}' = A\mathbf{u} \Rightarrow \mathbf{u}(t) = e^{At}\mathbf{u}(0)$. Stability: $\mathrm{Re}(\lambda_i) < 0 \Rightarrow \mathbf{u}\to 0$.

## Markov Matrices (L24)

Column-stochastic $M$: columns sum to 1, entries $\ge 0$. $\lambda = 1$ always an eigenvalue; steady state = eigenvector for $\lambda=1$, $\sum x_i = 1, x_i \ge 0$. $M^k \to $ rank-1 steady-state if all other $|\lambda| < 1$.

## Complex Matrices & FFT (L26)

Conjugate transpose $A^* = \overline{A}^T$. Hermitian $A^* = A$ → real spectrum, $A = U\Lambda U^*$. Unitary $U^*U = I$ → preserves complex inner product. DFT matrix $(F_N)_{kj} = \omega^{jk}$, $\omega = e^{-2\pi i/N}$; $F_N^*F_n = nI$. FFT: $O(N\log N)$ via dyadic factorisation.

## Jordan Form (L28)

$A = MJM^{-1}$, $J = \mathrm{diag}(J_k(\lambda))$, $J_k(\lambda) = \lambda I + N$ (1's on superdiagonal). Blocks for $\lambda$ = $\dim N(A-\lambda I)$; total size = algebraic multiplicity. Defective ⇒ not diagonalisable; Jordan is the canonical replacement.

## Linear Transformations & Change of Basis (L30/L31)

$T: V \to W$ linear; matrix $A$ has $j$-th column $= [T(\mathbf{v}_j)]_C$. Basis change: $A' = P^{-1}AP$ (similarity). Projection onto line $\mathbf{a}$: $P = \mathbf{a}\mathbf{a}^T/\mathbf{a}^T\mathbf{a}$.

## Left/Right Inverses & Pseudoinverse (L32)

Left inverse $A_L = (A^TA)^{-1}A^T$ exists iff $r = n$. Right inverse $A_R = A^T(AA^T)^{-1}$ exists iff $r = m$. Pseudoinverse $A^+ = V\Sigma^+U^T$; $\hat{\mathbf{x}} = A^+\mathbf{b}$ = least-squares, minimum-norm solution. $A A^+ = P_{C(A)}$, $A^+A = P_{C(A^T)}$.

---

*Source: L1–L35, Strang MIT 18.06 — formulated from all 26 cluster notes.*


**Up:** [[Reference_Index]] · [[Maths]]

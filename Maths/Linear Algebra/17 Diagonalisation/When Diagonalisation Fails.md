## Definition

Diagonalisation demands $n$ independent eigenvectors. A **defective** matrix doesn't have them: some eigenvalue $\lambda$ has algebraic multiplicity (times it appears as a root) exceeding its geometric multiplicity (dimension of its eigenspace). No full $S$ exists — $A = S\Lambda S^{-1}$ is impossible, full stop.

## The Intuition

Think of eigenvectors as load-bearing walls: a $3\times3$ matrix needs 3 independent ones to hold up the $S$ frame. A defective matrix is missing a wall — the eigenvalue showed up twice on paper (algebraic multiplicity 2) but only built one wall (geometric multiplicity 1). You can prop up the frame with a **generalised eigenvector** (Jordan form), but the clean diagonal picture is gone, and powers grow polynomially ($\sim k\lambda^{k-1}$ cross-terms) instead of purely exponentially.

## The tests that save you

- **Distinct eigenvalues $\Rightarrow$ diagonalisable.** $n$ different $\lambda$'s give $n$ independent eigenvectors automatically — the common case, and the reason random matrices "just work".
- **Symmetric $\Rightarrow$ diagonalisable** (orthogonally, no exceptions) — see [[Symmetric Matrices]].
- **Repeated $\lambda$ is only a suspect, not a conviction**: $I$ has $\lambda = 1$ thrice yet diagonalises trivially (every vector is an eigenvector). Check the eigenspace dimension: $\dim N(A - \lambda I) = $ algebraic multiplicity? Then fine.
- Triangular with distinct diagonal entries: diagonalisable (distinct eigenvalues by the diagonal read-off).

## Worked Examples

**Example 1 — the canonical defective matrix.** $A = \begin{bmatrix}2&1\\0&2\end{bmatrix}$: only eigenvalue $\lambda = 2$ (double root). $A - 2I = \begin{bmatrix}0&1\\0&0\end{bmatrix}$ has rank 1, nullity 1 — one eigenvector $(1,0)$ for a double eigenvalue. Defective: no $S$ exists. (Contrast with $2I$: same double eigenvalue, *two* eigenvectors, perfectly diagonalisable — repetition alone convicts no one.)

**Example 2 — powers betray the defect.** $A^k = \begin{bmatrix}2^k&k2^{k-1}\\0&2^k\end{bmatrix}$ — the off-diagonal grows an extra factor of $k$. Pure diagonal matrices grow like $\lambda^k$; defective ones sprout polynomial$\times$exponential cross-terms. This is the Jordan block $J = \lambda I + N$ ($N$ nilpotent) peeking through.

**Example 3 — shear intuition.** $A$ shears the plane: everything slides horizontally proportional to height. The $x$-axis is fixed pointwise (eigenvectors), but no second independent direction survives unturned — the shear *needs* the coupling to be a shear. Defectiveness is geometric, not a numerical accident.

**Key insight:** count eigenvectors, not eigenvalues — $n$ independent ones or no diagonalisation. Distinct spectrum and symmetry are the two great guarantees; everything else, check the nullity.

## Connections

- [[Diagonalisation]] — what defectiveness denies you
- [[Eigenvalues and Eigenvectors]] — algebraic vs geometric multiplicity live here
- [[Symmetric Matrices]] — the always-safe family (cluster 18)


**Up:** [[17 Diagonalisation_Index]] · [[Maths]]

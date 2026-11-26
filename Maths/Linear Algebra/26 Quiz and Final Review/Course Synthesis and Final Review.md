## Definition

A final synthesis of MIT 18.06, organising the course around its three big ideas and the equivalence statements that tie them together. The course moves from $A\mathbf{x} = \mathbf{b}$ (solving systems) to $A\mathbf{x} = \lambda\mathbf{x}$ (eigenstructure) to $A = U\Sigma V^T$ (SVD), with each layer generalising the last.

## The Big Picture

| Theme | Core object | Key question | Lectures |
|-------|-------------|--------------|----------|
| Solving | $A\mathbf{x} = \mathbf{b}$, elimination, LU | Does a solution exist? Is it unique? | L1–L13 |
| Geometry | Four subspaces, orthogonality, projections | What's the best approximation? | L14–L17 |
| Eigenstructure | $A\mathbf{x} = \lambda\mathbf{x}$, diagonalisation | How does $A$ act on its own axes? | L21–L24 |
| General form | SVD, pseudoinverse, Jordan | What does $A$ look like in the best bases? | L28, L29, L32 |
| Dynamics | $e^{At}$, ODEs, Markov | How does the system evolve? | L23, L24 |
| Change of view | Linear transformations, change of basis | Same map, different coordinates | L30–L31 |

## The Big Equivalence (square $A$)

For square $A$, all equivalent:
- $A$ invertible
- $r = n$, $N(A) = \{0\}$
- independent columns, columns span $\mathbb{R}^n$
- $\det A \ne 0$, no zero eigenvalue
- $A\mathbf{x} = \mathbf{b}$ has a unique solution for every $\mathbf{b}$

## Study Anchors

- **Four subspaces** — $C(A), N(A), C(A^T), N(A^T)$ with dimensions $r, n-r, r, m-r$; orthogonal pairs.
- **Diagonalisation vs Jordan** — diagonalise when possible; Jordan form is the fallback for defective matrices.
- **Projections and least squares** — $P = A(A^TA)^{-1}A^T$; $\hat{\mathbf{x}} = A^+\mathbf{b}$ when inconsistent.
- **Symmetric = spectral** — real eigenvalues, orthogonal eigenvectors, $Q\Lambda Q^T$; positive definite has four tests.
- **SVD is universal** — every matrix factors as $U\Sigma V^T$; gives rank, pseudoinverse, best rank-$k$ approximation.

## Traps

- **Don't confuse reviews with new material.** L33–L35 synthesise; if a concept feels new here, trace it back to its origin cluster.
- **Right vs left inverses** — only square invertible matrices have a two-sided inverse; everything else is one-sided or pseudoinverse.
- **$e^{At} \ne$ entrywise exponential** — it's a matrix function via series or Jordan/diagonalisation.

## Connections

- Every cluster in this track links back here through its concept notes; start at [[Linear Algebra_Index]] for the full map.

**Up:** [[26 Quiz and Final Review_Index]] · [[Maths]]

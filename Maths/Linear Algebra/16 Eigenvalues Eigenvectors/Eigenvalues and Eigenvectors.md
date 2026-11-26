## Definition

A non-zero vector $\mathbf{x}$ is an **eigenvector** of $A$ with **eigenvalue** $\lambda$ if $A$ merely stretches it, never rotates it:

$$A\mathbf{x} = \lambda\mathbf{x}, \qquad \mathbf{x} \ne 0$$

Rearranged, $(A - \lambda I)\mathbf{x} = 0$ needs a non-trivial solution — so $A - \lambda I$ must be singular:

$$\det(A - \lambda I) = 0 \quad \text{(the characteristic equation)}$$

This is a degree-$n$ polynomial: an $n\times n$ matrix has $n$ eigenvalues counting multiplicity (possibly complex, possibly repeated).

## The Intuition

Most vectors get tumbled by a matrix — rotated *and* stretched into unrecognisable directions. Eigenvectors are the matrix's **private axes**: along them, the transformation does nothing but scale. A rotation matrix's eigenvectors are complex because *no* real direction survives rotation unturned — which already tells you eigenvalues detect geometric character, not just numbers. Find the axes first; everything else (powers, exponentials, stability) follows.

## Computing them

1. Form $\det(A - \lambda I)$, solve the polynomial for $\lambda$'s.
2. For each $\lambda$, solve $(A - \lambda I)\mathbf{x} = 0$ — the nullspace *is* the eigenspace.
3. Free shortcut: eigenvalues of a **triangular** matrix sit on its diagonal (determinant of a triangular $A - \lambda I$ is the product of $a_{ii} - \lambda$).

Zero is an eigenvalue $\iff$ $A$ is singular ($\iff$ dependent columns $\iff$ zero pivot) — the eigenvalue lens replays the whole singularity story from cluster 6/14 in one line.

## Worked Examples

**Example 1 — full $2\times2$ workout.** $A = \begin{bmatrix}3&1\\1&3\end{bmatrix}$: $\det\begin{bmatrix}3-\lambda&1\\1&3-\lambda\end{bmatrix} = (3-\lambda)^2 - 1 = \lambda^2 - 6\lambda + 8$, so $\lambda = 4, 2$. For $\lambda = 4$: $\begin{bmatrix}-1&1\\1&-1\end{bmatrix}\mathbf{x} = 0$ gives $\mathbf{x}_1 = (1,1)$. For $\lambda = 2$: $\mathbf{x}_2 = (1,-1)$. Note they're orthogonal — no accident (preview: [[Symmetric Matrices]]).

**Example 2 — triangular freebie.** $T = \begin{bmatrix}2&5&9\\0&4&7\\0&0&6\end{bmatrix}$ has eigenvalues $2, 4, 6$ read straight off the diagonal. Elimination already triangularised your matrix? You've already found its eigenvalues.

**Example 3 — rotation has no (real) survivors.** $R_{90°} = \begin{bmatrix}0&-1\\1&0\end{bmatrix}$: characteristic polynomial $\lambda^2 + 1 = 0$, so $\lambda = \pm i$. Every real vector gets turned — consistent with no real eigenvectors existing.

**Key insight:** eigenvalues are found through the determinant (singularity detector), and each eigenspace is a nullspace — the whole course so far converges on this one computation. [What they *buy* you: Trace-Determinant-and-Powers]

## Connections

- [[Trace Determinant and Powers]] — trace/det from eigenvalues; $A^k$ via $\lambda^k$
- [[Diagonalisation]] — the payoff: decouple into independent eigen-axes (cluster 17)
- [[Ten Properties of Determinants]] — the singularity machinery underneath
- [[06 Complete Solutions_Index]]-style nullspaces — every eigenspace is one (cluster 6)


**Up:** [[16 Eigenvalues Eigenvectors_Index]] · [[Maths]]

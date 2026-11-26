## Definition

**Gram-Schmidt** turns independent vectors $\mathbf{a}_1, \dots, \mathbf{a}_n$ into orthonormal $\mathbf{q}_1, \dots, \mathbf{q}_n$ spanning the same nested subspaces: subtract from each $\mathbf{a}_k$ its projections onto all previous $\mathbf{q}$'s, then normalise. In matrix form this is the **QR factorisation**:

$$A = QR, \qquad Q^TQ = I,\;\; R \text{ upper triangular}$$

$R$ records exactly which combinations were subtracted — column $k$ of $R$ holds the coefficients that build $\mathbf{a}_k$ from $\mathbf{q}_1 \dots \mathbf{q}_k$.

## The Intuition

Building a staircase: each new step ($\mathbf{a}_k$) leans partly on the existing structure. Gram-Schmidt shaves off everything leaning on previous steps (the projections) until only the genuinely new direction remains, then cuts it to unit length. $Q$ is the finished clean staircase; $R$ is the diary of what was shaved off each step. And because $Q$'s columns are orthonormal, least squares becomes trivial: $R\hat{\mathbf{x}} = Q^T\mathbf{b}$ — triangular solve, no $(A^TA)^{-1}$ anywhere.

## The algorithm

$$\begin{aligned}
\mathbf{v}_1 &= \mathbf{a}_1, & \mathbf{q}_1 &= \mathbf{v}_1/|\mathbf{v}_1| \\
\mathbf{v}_2 &= \mathbf{a}_2 - (\mathbf{q}_1^T\mathbf{a}_2)\mathbf{q}_1, & \mathbf{q}_2 &= \mathbf{v}_2/|\mathbf{v}_2| \\
\mathbf{v}_3 &= \mathbf{a}_3 - (\mathbf{q}_1^T\mathbf{a}_3)\mathbf{q}_1 - (\mathbf{q}_2^T\mathbf{a}_3)\mathbf{q}_2, & \mathbf{q}_3 &= \mathbf{v}_3/|\mathbf{v}_3| \\
&\;\;\vdots
\end{aligned}$$

Why $R$ is triangular: $\mathbf{a}_k$ only ever involves $\mathbf{q}_1 \dots \mathbf{q}_k$ — later $\mathbf{q}$'s don't exist yet at step $k$. Diagonal of $R$ holds the norms $|\mathbf{v}_k|$ (positive by construction). Bonus: $Q^TQ = I$ makes $Q$ the perfect least-squares basis — projection is $QQ^T$, and $\hat{\mathbf{x}}$ comes from back-substitution on $R$.

## Worked Examples

**Example 1 — two vectors in $\mathbb{R}^3$.** $\mathbf{a}_1 = (1,1,0)$, $\mathbf{a}_2 = (1,0,1)$. $\mathbf{q}_1 = \frac{1}{\sqrt{2}}(1,1,0)$. Projection coefficient: $\mathbf{q}_1^T\mathbf{a}_2 = \frac{1}{\sqrt{2}}$. So $\mathbf{v}_2 = (1,0,1) - \frac{1}{2}(1,1,0) = (\tfrac{1}{2}, -\tfrac{1}{2}, 1)$, $|\mathbf{v}_2| = \frac{\sqrt{6}}{2}$, $\mathbf{q}_2 = \frac{1}{\sqrt{6}}(1,-1,2)$. Check: $\mathbf{q}_1^T\mathbf{q}_2 = 0$ ✓.

**Example 2 — least squares without normal equations.** Same $A = [\mathbf{a}_1\;\mathbf{a}_2] = QR$ with $R = \begin{bmatrix}\sqrt{2} & 1/\sqrt{2}\\0 & \sqrt{6}/2\end{bmatrix}$. For any $\mathbf{b}$, $\hat{\mathbf{x}}$ solves $R\hat{\mathbf{x}} = Q^T\mathbf{b}$ by back-substitution — two divisions, no matrix inverse. This is what serious software does (with Householder reflections instead of classical Gram-Schmidt, for stability).

**Example 3 — what the diagonal means.** If some $|\mathbf{v}_k| = 0$, vector $k$ added nothing new — $\mathbf{a}_k$ was dependent on its predecessors. So the zero pattern of $R$'s diagonal *detects dependence*: Gram-Schmidt is a dependence test disguised as an orthogonaliser.

**Key insight:** QR splits every matrix into "nice directions" ($Q$) times "combination recipe" ($R$) — and $R$'s shape (triangular) plus $Q$'s orthonormality dissolve least squares into back-substitution. [Projectors in this basis: Projection-Matrices]

## Connections

- [[Projection Matrices]] — $P = QQ^T$ when the basis is orthonormal
- [[Orthogonal Vectors and Subspaces]] · [[Orthogonal Complements]] — the L14 foundations (cluster 12)
- [[Least Squares]] — the problem QR exists to solve stably


**Up:** [[15 Projection Matrices Gram Schmidt_Index]] · [[Maths]]

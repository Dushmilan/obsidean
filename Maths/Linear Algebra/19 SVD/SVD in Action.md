## Definition

SVD earns its keep in four applications, all reading directly off $A = U\Sigma V^T$:

1. **Pseudoinverse**: $A^+ = V\Sigma^+U^T$ (reciprocate non-zero $\sigma$'s, transpose) — the inverse for non-square/singular $A$; $\hat{\mathbf{x}} = A^+\mathbf{b}$ is the least-squares solution.
2. **Low-rank approximation (Eckart–Young)**: $A_k = \sum_{i=1}^{k}\sigma_i\mathbf{u}_i\mathbf{v}_i^T$ is the *best* rank-$k$ approximation of $A$ (in Frobenius and spectral norm) — truncate the weakest channels.
3. **PCA**: principal components are the $\mathbf{v}_i$ of the centred data matrix; variances are $\sigma_i^2/(n-1)$.
4. **Rank & norms from $\Sigma$**: $\mathrm{rank} = \#\{\sigma_i > \text{tol}\}$; $|A|_2 = \sigma_1$; $|A|_F = \sqrt{\sum\sigma_i^2}$.

## The Intuition

Channels sorted by gain is a superpower: keep the loud channels, drop the whispers. An image's SVD channels carry big shapes first and fine grain later — keeping 50 of 1000 channels keeps the picture recognisable at 5% of the storage. The pseudoinverse does the same for solving: invert the channels that exist, ignore the ones that don't (instead of dividing by zero and exploding). PCA is this idea applied to data: the loudest directions *are* the signal.

## The greatest-hits derivations

- **Pseudoinverse solves least squares**: $\hat{\mathbf{x}} = A^+\mathbf{b} = V\Sigma^+U^T\mathbf{b}$ minimises $|A\mathbf{x} - \mathbf{b}|$; among minimisers it picks the smallest $|\hat{\mathbf{x}}|$ (zero weight on nullspace channels). When $A^TA$ is invertible this equals $(A^TA)^{-1}A^T\mathbf{b}$ — same answer, stabler computation.
- **Eckart–Young in one line**: error $|A - A_k|_F^2 = \sigma_{k+1}^2 + \cdots + \sigma_r^2$ — the truncation error is exactly the dropped channels' energy. Compress until the tail energy is acceptable.
- **PCA = SVD on centred data**: $X = U\Sigma V^T$ (rows = samples); columns of $V$ are principal directions, $\sigma_i^2/(n-1)$ the variance each explains. Scree plots are just $\sigma_i^2$ in disguise.

## Worked Examples

**Example 1 — pseudoinverse of a rank-1 matrix.** $A = \begin{bmatrix}1&1\\1&1\end{bmatrix} = 2\,\mathbf{u}_1\mathbf{v}_1^T$ (from [[Singular Value Decomposition]] Example 1): $A^+ = \frac{1}{2}\mathbf{v}_1\mathbf{u}_1^T = \frac{1}{8}\begin{bmatrix}1&1\\1&1\end{bmatrix}$. Check: $AA^+A = A$ ✓. Least squares $\hat{\mathbf{x}} = A^+\mathbf{b}$ splits $\mathbf{b}$'s column-space part evenly — the minimum-norm solution, no arbitrary nullspace component.

**Example 2 — compression arithmetic.** $1000\times1000$ image, rank 1000 → $10^6$ numbers. Rank-50 truncation: $U_{1000\times50} + 50$ $\sigma$'s $+ V_{1000\times50}$ = $100{,}050$ numbers ≈ 10% storage. Error $= \sqrt{\sigma_{51}^2 + \cdots}$ — for natural images the tail is tiny, so 10% storage looks nearly identical. This is the entire idea behind latent/semantic compression.

**Example 3 — noise filtering.** Data $= \text{signal (rank 3)} + \text{noise}$: full-rank data matrix, but $\sigma_4, \sigma_5, \dots$ are small and flat. Truncating at the "elbow" of the $\sigma$ plot keeps signal, discards noise floor — hard-threshold denoising with optimality guarantees (Eckart–Young).

**Key insight:** sort channels by gain, then keep/invert/exploit the loud ones — pseudoinverse, compression, PCA, and denoising are one idea.

## Connections

- [[Singular Value Decomposition]] — the factorisation all of this reads off
- [[Positive Definite Matrices]] — $\sigma_i^2 \ge 0$ because $A^TA \succeq 0$; covariance eigendecomposition is PCA
- [[Least Squares]] — $A^+$ generalises $(A^TA)^{-1}A^T$ to every shape and rank
- [[11 Feature Engineering and Scaling]]-style PCA in the ML track — same $\mathbf{v}_i$'s, applied


**Up:** [[19 SVD_Index]] · [[Maths]]

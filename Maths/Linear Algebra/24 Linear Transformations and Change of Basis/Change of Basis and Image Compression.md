## Definition

The **change-of-basis matrix** $P$ converts coordinates from basis $B$ to basis $C$: $[\mathbf{v}]_C = P[\mathbf{v}]_B$, where the columns of $P$ are the $B$-basis vectors written in $C$-coordinates. Under a basis change, a matrix $A$ representing $T: V \to V$ becomes $A' = P^{-1}AP$ (similarity).

**Image compression** via linear algebra: treat an image as a matrix (or each color channel), take its SVD $A = U\Sigma V^T$, and keep only the top $k$ singular values: $A_k = \sum_{i=1}^k \sigma_i\mathbf{u}_i\mathbf{v}_i^T$. This is the best rank-$k$ approximation (Eckart–Young).

## The Intuition

Changing basis doesn't change the vector — it changes the numbers you write down. A vector that's "complicated" in one basis can be sparse in another (e.g., a smooth image has few large Fourier/DCT coefficients). Compression exploits this: keep the few large coefficients, discard the small ones. The SVD finds the optimal basis for this automatically.

## Worked Examples

**Example 1 — change of basis.** Standard basis $B = \{e_1, e_2\}$, new basis $C = \{(1,1),(1,-1)\}$. Change-of-basis matrix $P = \begin{bmatrix}1&1\\1&-1\end{bmatrix}$ (columns are new basis vectors in old coordinates). $[\mathbf{v}]_C = P^{-1}[\mathbf{v}]_B$. For $\mathbf{v} = (3,1)$, $[\mathbf{v}]_B = (3,1)$, $[\mathbf{v}]_C = P^{-1}(3,1) = (2,1)$. Check: $2(1,1) + 1(1,-1) = (3,1)$ ✓.

**Example 2 — image compression.** A $512\times512$ grayscale image $A$ has rank up to 512. Keeping $k = 50$ singular values stores $50(512+512+1) \approx 51$k numbers instead of 262k — roughly 80% compression — while preserving the dominant visual structure in the leading singular vectors.

## Traps

- **$P$ vs $P^{-1}$ direction.** $P$ takes $B$-coordinates to $C$-coordinates via its columns; the matrix of $T$ transforms as $P^{-1}AP$ (note the inverse placement). Mixing them transposes the result.
- **Compression error.** Discarded energy is $\sum_{i>k}\sigma_i^2$ (Frobenius). Choose $k$ by the singular-value decay, not arbitrarily.

## Connections

- [[Linear Transformations]] — the matrix of $T$ under basis change (same lecture cluster)
- [[Singular Value Decomposition]] — $A_k$ best rank-$k$ approximation drives image compression (cluster 19)
- [[Fast Fourier Transform]] — the DFT/FFT is itself a change of basis to the frequency basis (cluster 22)

**Up:** [[24 Linear Transformations and Change of Basis_Index]] · [[Maths]]

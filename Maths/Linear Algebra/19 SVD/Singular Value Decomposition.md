## Definition

**Every** $m\times n$ matrix — square or not, invertible or not — factorises as:

$$A = U\Sigma V^T$$

- $U$ ($m\times m$, orthogonal): output directions — eigenvectors of $AA^T$.
- $V$ ($n\times n$, orthogonal): input directions — eigenvectors of $A^TA$.
- $\Sigma$ ($m\times n$, "diagonal"): singular values $\sigma_1 \ge \sigma_2 \ge \cdots \ge \sigma_r > 0$, where $\sigma_i^2$ are the non-zero eigenvalues shared by $A^TA$ and $AA^T$, and $r = \mathrm{rank}(A)$ = number of non-zero $\sigma$'s.

Equivalently, the rank-one expansion: $A = \sigma_1\mathbf{u}_1\mathbf{v}_1^T + \cdots + \sigma_r\mathbf{u}_r\mathbf{v}_r^T$.

## The Intuition

SVD says every linear map is just **rotate → stretch → rotate**: $V^T$ rotates into the input's natural axes, $\Sigma$ stretches each axis by $\sigma_i$ (and drops the dead ones), $U$ rotates into the output's natural axes. Eigen-decomposition ($S\Lambda S^{-1}$) needed a square matrix with enough eigenvectors; SVD needs nothing — it manufactures two perfect orthonormal bases out of $A^TA$ and $AA^T$, which are symmetric (see [[Symmetric Matrices]]) and therefore always diagonalisable. The singular values are the "gains" of each input-output channel, sorted strongest first.

## Construction (why it always works)

1. $A^TA$ is symmetric positive semidefinite → orthonormal eigenvectors $\mathbf{v}_i$ with eigenvalues $\sigma_i^2 \ge 0$.
2. Set $\mathbf{u}_i = A\mathbf{v}_i/\sigma_i$ for $\sigma_i > 0$ — these are orthonormal (check: $\mathbf{u}_i^T\mathbf{u}_j = \mathbf{v}_i^TA^TA\mathbf{v}_j/(\sigma_i\sigma_j) = 0$ for $i \ne j$) and are eigenvectors of $AA^T$.
3. Complete both to full bases. Then $AV = U\Sigma$, i.e. $A = U\Sigma V^T$.

Shapes to keep straight ($r = \mathrm{rank}$): full SVD pads $U, V$ square with $\Sigma$ padded by zeros; **reduced/economy** SVD keeps $U_{m\times r}$, $\Sigma_{r\times r}$, $V_{n\times r}$ — same product, no dead weight. Software returns economy by default.

## Worked Examples

**Example 1 — rank-1 by inspection.** $A = \begin{bmatrix}1&1\\1&1\end{bmatrix}$: rows identical, rank 1. $A^TA = \begin{bmatrix}2&2\\2&2\end{bmatrix}$, eigenvalues $4, 0$ → $\sigma_1 = 2$. $\mathbf{v}_1 = \frac{1}{\sqrt{2}}(1,1)$, $\mathbf{u}_1 = A\mathbf{v}_1/2 = \frac{1}{\sqrt{2}}(1,1)$. So $A = 2\,\mathbf{u}_1\mathbf{v}_1^T$ — the whole matrix is one outer product scaled by 2.

**Example 2 — diagonal, but sorted.** $A = \mathrm{diag}(1, -3)$: singular values are $|{-3}|, |1| = 3, 1$ (signs fold into $U$ or $V$; $\Sigma$ is non-negative by definition). $A = U\,\mathrm{diag}(3,1)\,V^T$ with the sign absorbed, e.g. $U = \mathrm{diag}(1,-1)$, $V = I$ up to ordering. Lesson: SVD sorts gains descending — the "first" channel is always the strongest.

**Example 3 — geometry of a $2\times2$.** $A = \begin{bmatrix}2&0\\0&1\end{bmatrix}$ maps the unit circle to an ellipse with semi-axes $2, 1$ — those *are* the singular values, along $\mathbf{u}_i = \mathbf{v}_i = \mathbf{e}_i$. In general: SVD reads off exactly how $A$ deforms the unit sphere into an ellipsoid, dead directions ($\sigma = 0$) flattened to nothing.

**Key insight:** $A = U\Sigma V^T$ is rotate-stretch-rotate for *any* matrix — the symmetric eigen-theory of $A^TA$ doing all the heavy lifting. [What it buys: SVD-in-Action]

## Connections

- [[SVD in Action]] — pseudoinverse, low-rank approximation, PCA
- [[Symmetric Matrices]] · [[Positive Definite Matrices]] — the machinery that makes SVD possible ($A^TA \succeq 0$)
- [[Gram Schmidt and QR]] — another "nice basis" factorisation; SVD is the ultimate one
- [[Rank One Matrices]] — each $\sigma_i\mathbf{u}_i\mathbf{v}_i^T$ term is rank one (cluster 9)


**Up:** [[19 SVD_Index]] · [[Maths]]

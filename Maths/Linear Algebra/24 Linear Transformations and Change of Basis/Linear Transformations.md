## Definition

A **linear transformation** $T: V \to W$ between vector spaces satisfies $T(\mathbf{v}+\mathbf{w}) = T(\mathbf{v}) + T(\mathbf{w})$ and $T(c\mathbf{v}) = cT(\mathbf{v})$. Once bases $B = \{\mathbf{v}_1,\dots,\mathbf{v}_n\}$ of $V$ and $C = \{\mathbf{w}_1,\dots,\mathbf{w}_m\}$ of $W$ are chosen, $T$ is represented by an $m\times n$ matrix $A$ whose $j$-th column is $[T(\mathbf{v}_j)]_C$ (the coordinates of $T(\mathbf{v}_j)$ in basis $C$).

Without bases, $T$ is coordinate-free; with bases, $T(\mathbf{v}) = A[\mathbf{v}]_B$.

## The Intuition

A matrix is not inherently a linear transformation — it's a representation of one, tied to chosen bases. The same transformation $T$ has different matrices in different bases. This is why $A = M^{-1}BM$ (similarity) captures "same map, new coordinates": changing the basis conjugates the matrix.

## Worked Examples

**Example 1 — differentiation.** $T = \frac{d}{dx}$ on polynomials of degree $\le 2$, with basis $\{1, x, x^2\}$ both in and out: $T(1)=0$, $T(x)=1$, $T(x^2)=2x$. So $A = \begin{bmatrix}0&1&0\\0&0&2\\0&0&0\end{bmatrix}$ (columns are coordinates of outputs). Nilpotent: $A^3 = 0$ (third derivative of a quadratic is zero).

**Example 2 — projection.** $T$ projects $\mathbb{R}^2$ onto the line spanned by $\mathbf{a} = (1,1)$. In the standard basis, $A = P = \frac{\mathbf{a}\mathbf{a}^T}{\mathbf{a}^T\mathbf{a}} = \frac12\begin{bmatrix}1&1\\1&1\end{bmatrix}$. In the basis $\{(1,1),(1,-1)\}$, $T$ is $\mathrm{diag}(1,0)$ — projection is trivial in its own eigenbasis.

## Traps

- **Columns are images of input basis vectors.** The $j$-th column is $T(\mathbf{v}_j)$ written in the *output* basis — a common transposition error.
- **Square $\ne$ endomorphism.** $T: V \to W$ with $V \ne W$ gives a rectangular matrix; only $V=W$ gives square and similarity/change-of-basis conjugacy.

## Connections

- [[Change of Basis and Image Compression]] — how the matrix of $T$ changes under new bases (same lecture cluster)
- [[Similar Matrices]] — $A = M^{-1}BM$ is change of basis for an endomorphism (cluster 23)
- [[Projections]] — projection as a linear transformation (cluster 13)

**Up:** [[24 Linear Transformations and Change of Basis_Index]] · [[Maths]]

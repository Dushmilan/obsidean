## Definition

The **Discrete Fourier Transform** maps $N$ samples $\mathbf{y} = (y_0,\dots,y_{N-1})$ to frequency coefficients $\mathbf{c}$:

$$c_k = \sum_{j=0}^{N-1} y_j\,\omega^{jk}, \qquad \omega = e^{-2\pi i/N}$$

In matrix form $\mathbf{c} = F_N\mathbf{y}$, where $(F_N)_{kj} = \omega^{kj}$. The inverse is $\mathbf{y} = \frac{1}{N}F_N^*\mathbf{c}$ with entries $\omega^{-kj}$.

The **Fast Fourier Transform (FFT)** computes this in $O(N\log N)$ instead of $O(N^2)$ by recursively splitting even and odd indices (Cooley–Tukey), factoring $F_N$ into sparse matrices.

## The Intuition

The FFT is a matrix factorisation story. $F_N$ is unitary (up to $\sqrt N$), so the DFT is just a change of basis into the complex exponential basis. The FFT exploits the symmetry $\omega^{j+(N/2)} = -\omega^j$ to reuse computations — a divide-and-conquer factorisation of $F_N$ into $\log N$ sparse stages, each costing $O(N)$.

## Worked Examples

**Example 1 — $N = 8$ factorisation.** $F_8$ splits into even/odd halves, each an $F_4$, connected by diagonal "twiddle" matrices $D_4 = \mathrm{diag}(1,\omega,\omega^2,\omega^3)$. Recurse: $F_4 \to F_2 \to F_1$. Three stages ($\log_2 8 = 3$), each $8$ butterfly operations → $24$ instead of $64$ multiplications.

**Example 2 — convolution.** Polynomial multiplication / signal convolution becomes pointwise multiplication in the frequency domain: multiply two transforms, inverse FFT back. This is why the FFT underlies modern signal processing.

## Traps

- **Indexing.** The FFT assumes indices $0,\dots,N-1$; off-by-one in the twiddle factors corrupts every output.
- **$N$ not a power of 2.** Radix-2 Cooley–Tukey needs $N = 2^m$; other sizes need mixed-radix or zero-padding to the next power of two.

## Connections

- [[Complex Matrices]] — $F_N$ is unitary; the DFT is a complex change of basis (same lecture)
- [[Orthogonal Vectors and Subspaces]] — unitary matrices preserve the complex inner product (cluster 12)
- [[Change of Basis and Image Compression]] — compression keeps large Fourier coefficients (cluster 24)

**Up:** [[22 Complex Matrices and FFT_Index]] · [[Maths]]

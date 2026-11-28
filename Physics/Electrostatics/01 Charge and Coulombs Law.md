# Charge and Coulomb's Law

**Definition**
Electrostatics is the study of electric charges at rest. The fundamental force between charges is described by Coulomb's Law.

**The Intuition**
Two point charges exert a force on each other through the electric field. Like charges repel, opposite charges attract. The force decreases with the square of the distance.

**Mathematics**
For two point charges $q_1, q_2$ separated by vector $\vec{r}_{12} = \vec{r}_2 - \vec{r}_1$:
$$\vec{F}_{12} = \frac{1}{4\pi\epsilon_0}\frac{q_1 q_2}{r_{12}^2}\hat{r}_{12}$$

where $\hat{r}_{12} = \vec{r}_{12}/r_{12}$ is the unit vector from $q_1$ to $q_2$, and $\epsilon_0$ is the vacuum permittivity.

**Superposition**
For $N$ charges, the total force on charge $i$ is the vector sum:
$$\vec{F}_i = \sum_{j \neq i} \frac{1}{4\pi\epsilon_0}\frac{q_i q_j}{r_{ij}^2}\hat{r}_{ij}$$

**Continuous Distributions**
- **Line charge** $\lambda$: $dq = \lambda dl$, $\vec{F} = \frac{1}{4\pi\epsilon_0}\int \frac{\lambda dl \cdot q}{r^2}\hat{r}$
- **Surface charge** $\sigma$: $dq = \sigma dA$, $\vec{F} = \frac{1}{4\pi\epsilon_0}\int \frac{\sigma dA \cdot q}{r^2}\hat{r}$
- **Volume charge** $\rho$: $dq = \rho dV$, $\vec{F} = \frac{1}{4\pi\epsilon_0}\int \frac{\rho dV \cdot q}{r^2}\hat{r}$

**Common traps:**
- Using $1/r^2$ for extended charge distributions without proper integration
- Confusing the test charge $q$ (feels the force) with the source charges that create the field
- Forgetting vector addition when multiple charges are present

**Takeaway:** Coulomb's Law gives the force between point charges; for continuous distributions, integrate using the superposition principle with proper vector treatment.

## Practice (try before peeking)

<details>
<summary>Calculate the field of a uniformly charged ring</summary>

**Setup:** A ring of total charge $Q$ and radius $R$ in the $xy$-plane, centered at the origin.

**Goal:** Find the electric field at a point on the $z$-axis at height $z$.

**Hint:** By symmetry, only the $z$-component survives. Use $dq = \lambda Rd\phi$ and $r = \sqrt{R^2 + z^2}$.
</details>

<details>
<summary>Calculate the force between two oppositely charged parallel plates</summary>

**Setup:** Two infinite parallel plates with surface charge densities $+\sigma$ and $-\sigma$, separated by distance $d$.

**Goal:** Find the force per unit area between the plates.

**Hint:** Use Gauss's Law to find the field of a single plate: $E = \sigma/(2\epsilon_0)$. The fields add between the plates.
</details>

**Common traps:**
- Confusing the field of a single plate $\sigma/(2\epsilon_0)$ with the field between two plates $\sigma/\epsilon_0$
- Forgetting that the field outside a charged plate is $\sigma/(2\epsilon_0)$ directed away from the plate
- Using $E = kQ/r^2$ for extended bodies without proper integration

**Takeaway:** Gauss's Law simplifies field calculations for symmetric charge distributions; the principle of superposition combines fields from multiple sources.
</details>

**Up:** [[Electrostatics_Index]]
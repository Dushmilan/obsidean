# Electric Fields

**Definition**
The electric field $\vec{E}$ at a point measures the force per unit charge that a test charge would experience at that point:
$$\vec{E} = \frac{\vec{F}}{q}$$

**The Intuition**
A charge creates a "slope" in space. The electric field describes the force per unit charge at each point. A positive test charge accelerates in the direction of $\vec{E}$; a negative test charge accelerates opposite to $\vec{E}$.

**Field of a Point Charge**
$$\vec{E} = \frac{1}{4\pi\epsilon_0}\frac{q}{r^2}\hat{r}$$

**Superposition**
The total field from multiple charges is the vector sum of individual fields:
$$\vec{E}_{\text{total}} = \sum_i \frac{1}{4\pi\epsilon_0}\frac{q_i}{r_i^2}\hat{r}_i$$

**Field of Common Distributions**
- **Infinitely long line charge** $\lambda$: $\vec{E} = \frac{\lambda}{2\pi\epsilon_0 r}\hat{r}$ (cylindrical symmetry)
- **Infinitely charged plane** $\sigma$: $\vec{E} = \frac{\sigma}{2\epsilon_0}\hat{n}$ (uniform, direction perpendicular to plane)
- **Uniformly charged sphere** (outside): $\vec{E} = \frac{1}{4\pi\epsilon_0}\frac{Q}{r^2}\hat{r}$ (same as point charge)
- **Uniformly charged sphere** (inside): $\vec{E} = \frac{1}{4\pi\epsilon_0}\frac{Qr}{R^3}\hat{r}$

**Common traps:**
- Using $1/r^2$ for all distributions without checking symmetry
- Confusing the field of a line charge $\lambda/(2\pi\epsilon_0 r)$ with point charge $kq/r^2$
- Forgetting that the plane field is independent of distance

**Takeaway:** The electric field describes the force per unit charge in space; symmetry simplifies calculations enormously.

## Practice (try before peeking)

<details>
<summary>Derive the field of a uniformly charged infinite plane</summary>

**Setup:** A plane with surface charge density $\sigma$ at $z=0$.

**Solution:** Use a Gaussian "pillbox" enclosing some of the charge. By symmetry, $\vec{E}$ is perpendicular to the plane and has the same magnitude on both sides. Gauss's Law: $\oint \vec{E}\cdot d\vec{A} = Q_{\text{enc}}/\epsilon_0$. Each pillbox end contributes $E \cdot A$, total enclosed charge is $\sigma A$. So $2EA = \sigma A/\epsilon_0$, giving $E = \sigma/(2\epsilon_0)$.
</details>

<details>
<summary>Calculate the field outside a uniformly charged sphere</summary>

**Setup:** A sphere of radius $R$ with total charge $Q$, uniformly distributed.

**Solution:** For $r > R$, use a spherical Gaussian surface. By symmetry, $E$ is radial and constant on the surface. Gauss's Law: $E \cdot 4\pi r^2 = Q/\epsilon_0$, so $E = \frac{1}{4\pi\epsilon_0}\frac{Q}{r^2}$. This is identical to a point charge.
</details>

**Common traps:**
- Applying the point-charge formula $kq/r^2$ without verifying the distribution is spherically symmetric
- Confusing the field inside a uniformly charged sphere ($E \propto r$) with the field outside ($E \propto 1/r^2$)
- Forgetting that the field inside a conductor is zero in electrostatic equilibrium

**Takeaway:** Gauss's Law is the primary tool for calculating electric fields with symmetry; the field outside a spherically symmetric distribution is identical to that of a point charge at the center.
</details>

**Up:** [[Electrostatics_Index]]
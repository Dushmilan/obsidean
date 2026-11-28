# Gauss Law

**Definition**
Gauss Law relates the electric flux through a closed surface to the charge enclosed by that surface:
$$\Phi_E = \oint \vec{E} \cdot d\vec{A} = \frac{Q_{\text{enc}}}{\epsilon_0}$$

**The Physics**
The total electric flux through a closed surface depends only on the charge inside that surface, not on the surface's shape or the charge's distribution (as long as we know the total enclosed charge).

**The Differential Form**
$$\nabla \cdot \vec{E} = \frac{\rho}{\epsilon_0}$$

This states that the divergence of the electric field at a point equals the charge density at that point divided by $\epsilon_0$.

**Symmetry Cookbook**
When applying Gauss Law, choose a Gaussian surface that exploits the symmetry of the charge distribution:

| Distribution | Gaussian Surface | Direction of $\vec{E}$ |
|---|---|---|
| **Point charge** | Sphere | Radial |
| **Infinitely long line charge** | Cylinder | Radial (away from line) |
| **Infinitely charged plane** | Pillbox | Perpendicular to plane |
| **Uniformly charged sphere** | Sphere | Radial |
| **Infinite slab** | Pillbox | Perpendicular to slab |

**Common traps:**
- Using Gauss's Law when there's no symmetry (the integral can't be evaluated)
- Choosing a Gaussian surface that doesn't exploit the symmetry of the charge distribution
- Forgetting that Gauss's Law gives the total flux, not the field at every point (unless symmetry simplifies it)

**Takeaway:** Gauss's Law is the primary tool for calculating electric fields when there is spatial symmetry; the differential form $\nabla \cdot \vec{E} = \rho/\epsilon_0$ connects the field to the charge density at each point.

## Practice (try before peeking)

<details>
<summary>Derive the field of an infinitely long line charge using Gauss's Law</summary>

**Setup:** A line charge with linear charge density $\lambda$ along the $z$-axis.

**Solution:** Choose a cylindrical Gaussian surface of radius $r$ and length $L$, coaxial with the line charge. By symmetry, $\vec{E}$ is radial and constant in magnitude on the curved surface. Flux through the curved surface: $E \cdot 2\pi r L$. Enclosed charge: $\lambda L$. Gauss's Law: $E \cdot 2\pi r L = \lambda L / \epsilon_0$, so $E = \frac{\lambda}{2\pi\epsilon_0 r}$.
</details>

<details>
<summary>Determine the field inside a uniformly charged sphere</summary>

**Setup:** A sphere of radius $R$ with total charge $Q$, uniformly distributed.

**Solution:** Choose a spherical Gaussian surface of radius $r < R$. The enclosed charge is $Q_{\text{enc}} = Q(r/R)^3$ (charge density is uniform). Gauss's Law: $E \cdot 4\pi r^2 = Q(r/R)^3 / \epsilon_0$, so $E = \frac{1}{4\pi\epsilon_0}\frac{Qr}{R^3}$.
</details>

**Common traps:**
- Applying the outside formula $E = \frac{1}{4\pi\epsilon_0}\frac{Q}{r^2}$ inside the sphere
- Forgetting that only the charge inside the Gaussian surface contributes to the field
- Confusing the total charge $Q$ with the enclosed charge $Q_{\text{enc}}$

**Takeaway:** Gauss's Law reveals that inside a uniformly charged sphere, the field increases linearly with $r$; only enclosed charge matters.

</details>

**Up:** [[Electrostatics_Index]]
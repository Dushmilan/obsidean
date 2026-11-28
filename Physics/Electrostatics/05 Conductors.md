# Conductors

**Definition**
A conductor is a material in which electric charges are free to move. In electrostatics, charges reside on the surface, and the interior field is zero.

**The Electric Field Inside a Conductor**
$$\vec{E} = 0 \quad \text{(inside conductor material)}$$

This is a direct consequence of Gauss's Law: if there were an electric field, charges would move, contradicting the assumption of electrostatics.

**Key Properties of Conductors**

1. **All charge resides on the surface**
   - In equilibrium, excess charge moves to the outer surface
   - The interior has zero charge density: $\rho = 0$

2. **The electric field at the surface is perpendicular to the surface**
   - $\vec{E} = \frac{\sigma}{\epsilon_0}\hat{n}$, where $\sigma$ is the surface charge density and $\hat{n}$ is the outward unit normal

3. **The potential is constant throughout the conductor**
   - Since $\vec{E} = 0$, $\vec{E} = -\nabla V = 0$, so $V = \text{constant}$

4. **Charge induction and shielding**
   - A charge brought near a conductor induces opposite charge on the near surface and like charge on the far surface
   - A closed conducting shell shields its interior from external electric fields (Faraday cage)

**Coaxial Cable / Spherical Capacitor**
- For a spherical conductor of radius $R$ with charge $Q$: $V = \frac{1}{4\pi\epsilon_0}\frac{Q}{R}$, $E = \frac{1}{4\pi\epsilon_0}\frac{Q}{r^2}$ (for $r > R$)
- For a cylindrical conductor of radius $R$ with charge per unit length $\lambda$: $V = \frac{\lambda}{2\pi\epsilon_0}\ln(R/r)$ (approximate), $E = \frac{\lambda}{2\pi\epsilon_0 r}$

**Common traps:**
- Assuming the field inside a conductor is zero only for electrostatic equilibrium (time-varying fields produce eddy currents)
- Confusing the field just outside a conductor $\sigma/\epsilon_0$ with the field inside ($\vec{E} = 0$)
- Forgetting that shielding works only for static fields (time-varying fields penetrate conductors)

**Takeaway:** In electrostatics, charge resides on conductor surfaces, the interior field is zero, and the conductor is an equipotential body. Conductors enable capacitors and electromagnetic shielding.

## Practice (try before peeking)

<details>
<summary>Derive the field just outside a charged conductor</summary>

**Setup:** A conductor with surface charge density $\sigma$. Use a Gaussian "pillbox" with one end inside the conductor (where $\vec{E} = 0$) and the other end just outside.

**Solution:** Flux through the pillbox: $E \cdot A$ (only the end outside contributes). Enclosed charge: $\sigma A$. Gauss's Law: $E \cdot A = \sigma A / \epsilon_0$, so $E = \sigma / \epsilon_0$. The field is perpendicular to the surface.
</details>

<details>
<summary>Verify the conductor is an equipotential</summary>

**Solution:** Since $\vec{E} = 0$ inside the conductor, $\vec{E} = -\nabla V = 0$, which means $V = \text{constant}$ throughout the conductor. This is a direct consequence of the fundamental theorem of calculus for gradients.
</details>

**Common traps:**
- Assuming the field inside ANY material is zero (only true for conductors in electrostatic equilibrium)
- Confusing the field just outside ($\sigma/\epsilon_0$) with the field inside ($\vec{E} = 0$)
- Forgetting that charge induction happens when an external charge is brought near

**Takeaway:** In electrostatics, a conductor's interior field is zero, all charge resides on its surface, and it is an equipotential body — the basis of the Faraday cage effect.

</details>

**Up:** [[Electrostatics_Index]]
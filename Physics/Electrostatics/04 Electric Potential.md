# Electric Potential

**Definition**
The electric potential $V$ at a point is the work per unit charge required to bring a test charge from infinity to that point:
$$V = -\int_{\infty}^P \vec{E} \cdot d\vec{l}$$

**The Relationship Between Field and Potential**
$$\vec{E} = -\nabla V$$

In component form:
$$E_x = -\frac{\partial V}{\partial x},\quad E_y = -\frac{\partial V}{\partial y},\quad E_z = -\frac{\partial V}{\partial z}$$

**Potential of a Point Charge**
$$V = \frac{1}{4\pi\epsilon_0}\frac{q}{r}$$

**Potential Difference**
$$V_{AB} = V_A - V_B = -\int_A^B \vec{E} \cdot d\vec{l}$$

**Equipotential Surfaces**
Surfaces where $V = \text{constant}$. The electric field is always perpendicular to equipotential surfaces.

**Common traps:**
- Confusing electric potential (scalar, volts) with electric field (vector, V/m)
- Forgetting that potential is defined relative to a reference point (usually infinity)
- Adding potentials scalarly when fields must be added as vectors

**Takeaway:** Electric potential is a scalar function whose gradient gives the electric field; equipotential surfaces are always perpendicular to field lines.

## Practice (try before peeking)

<details>
<summary>Calculate the potential of a uniformly charged ring at a point on the z-axis</summary>

**Setup:** A ring of total charge $Q$ and radius $R$ in the $xy$-plane, centered at the origin. Find $V$ at height $z$.

**Solution:** Start from the point-charge potential $dV = \frac{1}{4\pi\epsilon_0}\frac{dq}{r}$, where $r = \sqrt{R^2 + z^2}$. By symmetry, all charge elements are at the same distance from the field point. Integrate: $V = \frac{1}{4\pi\epsilon_0}\frac{Q}{\sqrt{R^2 + z^2}}$.
</details>

<details>
<summary>Relate the electric field of a line charge to its potential</summary>

**Setup:** An infinite line charge with linear charge density $\lambda$. We know $E = \frac{\lambda}{2\pi\epsilon_0 r}$ radially outward.

**Solution:** $E = -\frac{dV}{dr}$, so $dV = -E dr = -\frac{\lambda}{2\pi\epsilon_0} dr$. Integrate from $r$ to $\infty$: $V(r) = -\int_\infty^r E dr = \frac{\lambda}{2\pi\epsilon_0} \ln r + C$. The constant $C$ is set by choosing a reference point.
</details>

**Common traps:**
- Confusing potential (scalar, volts) with field (vector, V/m)
- Adding potentials directly without considering the path integral
- Forgetting that $\vec{E} = -\nabla V$ means the field points in the direction of steepest *decrease* of potential

**Takeaway:** Electric potential is a scalar function; the electric field is its negative gradient. The reference point for potential matters.

</details>

**Up:** [[Electrostatics_Index]]
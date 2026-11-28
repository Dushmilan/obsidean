# Electrostatics

First-course university electrostatics, vector-calculus based (Griffiths Ch. 1–3). Builds on A/L Unit 05. NO YAML frontmatter.

## The Scope
This course covers electrostatics at the level of Griffiths Ch. 1–3, building on A/L Unit 05.1 Electric Fields. It introduces the vector calculus formalism (div, grad, curl, integral theorems) that underpins all field theory.

## The Intuition
A charge creates a "slope" in space; other charges feel a force along it. Potential is the height of the slope; field is its steepness. The field concept replaced "action at a distance" and became central to all field theory.

## Practice (try before peeking)

<details>
<summary>Coulomb's Law</summary>

Two point charges $q_1, q_2$ separated by distance $r$ exert a force:
$$\vec{F} = \frac{1}{4\pi\epsilon_0}\frac{q_1 q_2}{r^2}\hat{r}$$

The superposition principle: the total force on a charge is the vector sum of forces from all other charges.
</details>

<details>
<summary>Electric Field of a Point Charge</summary>

The electric field of a point charge $q$:
$$\vec{E} = \frac{1}{4\pi\epsilon_0}\frac{q}{r^2}\hat{r}$$

**Common traps:** Confusing $\vec{E}$ (field, slope) with $\vec{F}$ (force); forgetting the $\hat{r}$ direction.

**Takeaway:** $\vec{E}$ describes the force per unit charge that a test charge would experience at each point in space.
</details>

**Up:** [[Electrostatics_Index]]

**Common traps:**
- Confusing $\vec{E}$ (field) with $\vec{F}$ (force): $\vec{F} = q\vec{E}$
- Forgetting the vector direction $\hat{r}$ in point-charge field
- Assuming $1/r^2$ dependence works for all charge configurations (only for point charges)

**Takeaway:** Electrostatics combines vector calculus with physical intuition about charge interactions; superposition is the core organizing principle.
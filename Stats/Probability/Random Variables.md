# Random Variables

## Definition

A random variable assigns a number to each outcome of a random process.

- **Discrete:** PMF $P(X=x)$; $E[X] = \sum xP(X=x)$, $\text{Var}(X) = \sum (x-\mu)^2P(X=x)$.
- **Continuous:** PDF $f(x)$; $E[X] = \int x f(x)dx$, $\text{Var}(X) = \int (x-\mu)^2 f(x)dx$.
- **CDF** (both): $F(x) = P(X \le x)$.

**Linearity:** $E[aX+b] = aE[X]+b$; $\text{Var}(aX+b) = a^2\text{Var}(X)$.

## The Intuition

A rule assigning numbers to outcomes: "number of heads in 10 flips" (0–10), "height of a random student". The *distribution* describes which values are likely and which are rare — the full uncertainty picture.

**PMF vs PDF — the key difference:**

| | Discrete (PMF) | Continuous (PDF) |
|---|---|---|
| **What it shows** | $P(X = x)$ for each value | Density at each point |
| **Can exceed 1?** | No — probabilities sum to 1 | Yes — only *area* must be 1 |
| **Single point probability** | Meaningful (e.g., $P(X=3) = 0.2$) | Always 0 — only intervals matter |
| **Example** | Coin flips, dice rolls | Height, weight, time |

**Why PDF values can exceed 1:** The PDF is density, not probability. Think of it as "probability per unit length." A narrow, tall peak means the random variable is very likely to land in that small interval.

## The Toolkit

| Quantity | Discrete | Continuous |
|----------|----------|-----------|
| Expected value | $\sum xP(X=x)$ | $\int xf(x)dx$ |
| Variance | $\sum (x-\mu)^2P(X=x)$ | $\int (x-\mu)^2f(x)dx$ |
| Shortcut | $\text{Var} = E[X^2] - (E[X])^2$ | same |
| CDF | $\sum_{x\le k}P(X=x)$ | $\int_{-\infty}^x f(t)dt$ |

## Derivation

$\text{Var}(X) = E[(X-\mu)^2] = E[X^2] - 2\mu E[X] + \mu^2 = E[X^2] - \mu^2$. The linearity of $E$ follows from the definition; the $a^2$ in variance comes from squaring the deviation. [Full derivations: [[Introduction to Probability]]]

## Method

1. Identify discrete vs continuous → use sums or integrals.
2. Variance via the shortcut $E[X^2] - (E[X])^2$.
3. Linear transforms: mean shifts by $b$, spread scales by $|a|$ (variance by $a^2$).

## Worked Examples

**Setup:** A fair die, $X$ = number shown. Find $E[X]$, $\text{Var}(X)$.

**Solution:** $E[X] = 3.5$. $E[X^2] = 91/6$. $\text{Var}(X) = 91/6 - 12.25 \approx 2.92$; $\text{SD} \approx 1.71$.

**Key insight:** The expected value 3.5 isn't a possible outcome — means are averages, not typical values.

---

**Setup:** $E[X] = 10$, $\text{Var}(X) = 4$. Mean and variance of $Y = 3X + 2$?

**Solution:** $E[Y] = 32$; $\text{Var}(Y) = 9\times4 = 36$; $\text{SD}(Y) = 6$.

**Key insight:** Adding a constant shifts the mean but not the spread; multiplying scales the SD by $|a|$.

---

**Setup:** $X$ is uniform on $[0, 10]$. Find $E[X]$, $\text{Var}(X)$, and $P(3 < X < 7)$.

**Solution:** $E[X] = 5$, $\text{Var}(X) = 100/12 \approx 8.33$. $P(3 < X < 7) = 0.4$ (just the interval length divided by total).

**Key insight:** For uniform, probabilities are lengths — the PDF is flat at $1/(b-a)$ everywhere.

---

**Setup:** A continuous random variable has PDF $f(x) = 2x$ for $0 \le x \le 1$. Find $E[X]$.

**Solution:** $E[X] = \int_0^1 x \cdot 2x \, dx = \int_0^1 2x^2 \, dx = 2/3$. The PDF is valid since $\int_0^1 2x \, dx = 1$.

**Key insight:** Always verify the PDF integrates to 1 before computing expectations.

## Common Traps

- Treating a PDF value as a probability — $P(X=x) = 0$ for continuous; only intervals count
- $f(x)$ can exceed 1 — the *area* must be 1
- $\text{Var}(aX+b) = a^2\text{Var}(X)$ — the $b$ vanishes because shifting doesn't change spread
- Using PMF formulas for continuous variables (sums vs integrals)
- Forgetting to check that a PDF integrates to 1

## Practice (try before peeking)

<details>
<summary>$X$ has PMF $P(X=1) = 0.3$, $P(X=2) = 0.5$, $P(X=3) = 0.2$. Find $E[X]$ and $\text{Var}(X)$.</summary>

$E[X] = 1(0.3) + 2(0.5) + 3(0.2) = 1.9$. $E[X^2] = 1(0.3) + 4(0.5) + 9(0.2) = 4.1$. $\text{Var}(X) = 4.1 - 1.9^2 = 0.49$.

</details>

<details>
<summary>If $\text{Var}(X) = 5$, what is $\text{Var}(2X - 3)$?</summary>

$\text{Var}(2X - 3) = 4 \times 5 = 20$. The constant $-3$ disappears; the multiplier $2$ gets squared.

</details>

## Connections

- [[Introduction to Probability]] · [[Common Distributions]] · [[Central Limit Theorem]]
- [[Maths/Pure/04 Calculus/04 Integration/04.4 Integration]] — continuous expectations

**1-line takeaway:** A random variable turns outcomes into numbers; expected value is the long-run average, variance measures the spread, and linearity of expectation makes calculations easy.


**Up:** [[Probability_Index]] · [[Stats_Index]]

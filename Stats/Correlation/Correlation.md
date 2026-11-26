# Correlation

## Definition

A single number summarising the strength and direction of a linear relationship:

$$r = \frac{1}{n-1}\sum z_{x_i}z_{y_i} = \frac{\sum(x_i-\bar{x})(y_i-\bar{y})}{\sqrt{\sum(x_i-\bar{x})^2\sum(y_i-\bar{y})^2}}, \qquad r \in [-1, +1]$$

| $r$ | Interpretation |
|-----|----------------|
| $+1$ | perfect positive linear |
| $0.7$–$1$ | strong positive |
| $0$–$0.3$ | weak positive |
| $0$ | no *linear* relationship |
| $-0.7$ to $-1$ | strong negative |
| $-1$ | perfect negative linear |

## The Intuition

Plot study hours vs exam scores: points clustering along an upward line → strong positive $r$; random scatter → near 0; upward hours predicting lower scores → negative.

## The Toolkit

| Quantity | Formula |
|----------|---------|
| Correlation | $r = \frac{\sum(x-\bar{x})(y-\bar{y})}{\sqrt{\sum(x-\bar{x})^2\sum(y-\bar{y})^2}}$ |
| Standardised score | $z_x = \frac{x-\bar{x}}{s_x}$ |
| $r$ in z-scores | $r = \frac{1}{n-1}\sum z_x z_y$ |

## Derivation

The numerator is the sum of cross-products of deviations — how $x$ and $y$ co-vary. The denominator standardises by each variable's total variation, forcing $r$ into $[-1,+1]$. Full derivations: [Pearson Coefficient Coefficient]

## Method

1. Always plot the scatterplot first — $r$ alone can mislead.
2. Compute $r$; interpret direction (sign) and strength (magnitude).
3. Check for outliers — they can inflate or deflate $r$ dramatically.

## Worked Examples

**Setup:** A perfect parabola. What is $r$?

**Solution:** $r = 0$ — the relationship is strong but *not linear*.

**Key insight:** $r$ only measures linear relationships — the number alone can mislead.

---

**Setup:** Height vs weight in a class: $r = 0.7$. What does this tell you?

**Solution:** Strong positive linear relationship — taller people tend to weigh more. R² = 0.49, so 49% of weight variation is explained by height.

**Key insight:** Correlation doesn't tell you *why* — genetics, nutrition, and exercise all contribute.

---

**Setup:** You add an outlier to a dataset with $r = 0.8$. The outlier is at (100, 0) — far from the trend. What happens to $r$?

**Solution:** $r$ drops dramatically, possibly to 0.3 or lower. One point can dominate the calculation.

**Key insight:** Always plot your data. A single outlier can turn a strong correlation into a weak one (or vice versa).

---

## Spurious Correlations

Correlation ≠ causation. Some famous examples:

| Correlation | Real explanation |
|-------------|------------------|
| Ice cream sales ↔ drowning deaths | Lurking variable: summer heat |
| Shoe size ↔ reading ability | Lurking variable: age |
| Nicolas Cage films ↔ pool drownings | Coincidence (n=8 years) |
| Pirate prevalence ↔ global temperature | Spurious (n small, trends over time) |

**Three reasons $r$ can be high without causation:**

1. **Lurking variable** — a third variable drives both (age → shoe size AND reading)
2. **Reverse causation** — $B$ causes $A$, not the other way around
3. **Pure coincidence** — with enough variables, some will correlate by chance

## Common Traps

- $r$ measures *linear* association only — curved relationships can have $r = 0$
- Correlation doesn't imply causation — always consider lurking variables
- Outliers dominate $r$ — inspect the plot before computing
- Units don't matter ($r$ is unitless) but scaling does change $r$ for some formulas — use standardised form
- High $r$ doesn't mean the relationship is important — check effect size and context

## Practice (try before peeking)

<details>
<summary>You find $r = 0.95$ between daily coffee consumption and hours slept. Can you conclude coffee helps you sleep?</summary>

Almost certainly not. This is likely reverse causation (people who sleep less drink more coffee) or a lurking variable (stress causes both poor sleep and more coffee). Design an experiment to test causation.

</details>

<details>
<summary>A scatterplot shows a perfect circle. What is $r$?</summary>

$r = 0$ — the relationship is perfectly symmetric with no linear trend. For every positive deviation in $x$, there's a matching negative deviation in $y$.

</details>

## Connections

- [[Pearson Coefficient Coefficient]] · [[Linear Regression]] - the next step
- [[Bias in Sampling]] - study design limits interpretation
- [[Maths/Pure/01 Algebra/04 Polynomials/04 Polynomials]] - squared sums

**1-line takeaway:** Correlation $r$ measures linear strength from -1 to +1; always plot first, and remember correlation never proves causation.


**Up:** [[Correlation_Index]] · [[Stats_Index]]

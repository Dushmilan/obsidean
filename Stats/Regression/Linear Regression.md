# Linear Regression

## Definition

Fitting a line to predict one variable from another:

$$\hat{y} = a + bx, \qquad b = r\cdot\frac{s_y}{s_x}, \qquad a = \bar{y} - b\bar{x}$$

$b$ = slope (change in $y$ per unit $x$); $a$ = intercept (predicted $y$ at $x = 0$). The line always passes through $(\bar{x}, \bar{y})$.

## The Intuition

Draw a straight line through a cloud of points — as close to all of them as possible. Least squares minimises the sum of squared vertical distances (residuals) between the points and the line.

## The Toolkit

| Quantity | Formula | Meaning |
|----------|---------|---------|
| Slope | $b = r\frac{s_y}{s_x}$ | Change in $y$ per unit $x$ |
| Intercept | $a = \bar{y} - b\bar{x}$ | Predicted $y$ when $x = 0$ |
| Residual | $e_i = y_i - \hat{y}_i$ | Vertical distance from point to line |
| Residual sum | $\sum e_i = 0$ | By construction |
| R² | $r^2$ | Proportion of variance in $y$ explained by $x$ |
| SSE | $\sum e_i^2$ | Sum of squared residuals (unexplained variation) |
| SST | $\sum(y_i - \bar{y})^2$ | Total variation in $y$ |
| R² (alt) | $1 - \frac{\text{SSE}}{\text{SST}}$ | Proportion explained |

## Derivation

Minimise $\sum(y_i - a - bx_i)^2$ by setting the partial derivatives to zero — solving the two normal equations gives $b = r s_y/s_x$ and $a = \bar{y} - b\bar{x}$. [Full derivations: [[Maths/Pure/04 Calculus/08 Partial Differentiation/04.8 Partial Differentiation]]]

## Assessing Fit: R²

**R²** (coefficient of determination) tells you how well the line explains the data:

$$R^2 = r^2 = 1 - \frac{\text{SSE}}{\text{SST}}$$

| R² | Interpretation |
|----|----------------|
| 0.9 | 90% of variance explained — strong fit |
| 0.5 | 50% explained — moderate fit |
| 0.1 | 10% explained — weak fit |
| 0 | No linear relationship |

**Key insight:** R² is just $r$ squared — correlation squared tells you explanatory power. But R² never decreases when you add predictors (even useless ones), which is why we use adjusted R² in multiple regression.

## Residual Analysis

After fitting, always plot residuals ($e_i$ vs $\hat{y}_i$ or $x_i$):

| Pattern | Meaning | Action |
|---------|---------|--------|
| Random scatter | Model is appropriate | Proceed |
| Curved pattern | Non-linear relationship | Try transformation or non-linear model |
| Fan shape (heteroscedasticity) | Variance changes with $x$ | Weighted least squares or transform $y$ |
| Outlier far from others | Influential point | Investigate — remove? robust regression? |

**Rule of thumb:** If you can see a pattern in the residuals, the model is missing something.

## Assumptions: LINE

For inference (confidence intervals, hypothesis tests on $b$), check:

| Letter | Assumption | How to check |
|--------|------------|--------------|
| **L** | **Linearity** — relationship is linear | Scatterplot; residual plot has no curve |
| **I** | **Independence** — observations are independent | Study design; no time series autocorrelation |
| **N** | **Normality** — residuals are normal | Q-Q plot; histogram of residuals |
| **E** | **Equal variance** — residuals have constant spread | Residual plot; no fan shape |

**Note:** For prediction only (not inference), you need L and I but not N and E.

## Method

1. Check the scatterplot is roughly linear.
2. Compute $\bar{x}, \bar{y}, s_x, s_y, r$.
3. $b = r s_y/s_x$; $a = \bar{y} - b\bar{x}$.
4. Sanity check: the line passes through the means.

## Worked Examples

**Setup:** Given $\bar{x} = 50$, $\bar{y} = 80$, $s_x = 10$, $s_y = 15$, $r = 0.8$, find the line.

**Solution:** $b = 0.8\times\frac{15}{10} = 1.2$; $a = 80 - 1.2\times50 = 20$. So $\hat{y} = 20 + 1.2x$.

**Key insight:** Each unit of $x$ predicts $+1.2$ units of $y$. R² = 0.64, so 64% of the variance in $y$ is explained by $x$.

---

**Setup:** Study hours vs exam scores: $\bar{x} = 8$, $\bar{y} = 72$, $s_x = 2$, $s_y = 10$, $r = 0.9$. Predict the score for someone who studies 10 hours.

**Solution:** $b = 0.9\times\frac{10}{2} = 4.5$; $a = 72 - 4.5\times8 = 36$. So $\hat{y} = 36 + 4.5x$. For $x = 10$: $\hat{y} = 36 + 45 = 81$.

**Key insight:** Each additional hour of study predicts a 4.5-point increase. R² = 0.81 — study hours explain 81% of the score variation.

---

**Setup:** A residual plot shows a clear U-shaped pattern. What does this mean?

**Solution:** The relationship is non-linear — the straight line misses the curvature. The model underpredicts for low and high $x$, overpredicts for middle $x$.

**Key insight:** Always check residuals. A good R² can hide a bad model if the relationship is curved.

---

## Practice (try before peeking)

<details>
<summary>Given $\bar{x} = 30$, $\bar{y} = 50$, $s_x = 5$, $s_y = 8$, $r = 0.6$. Find the regression line and interpret R².</summary>

$b = 0.6 \times \frac{8}{5} = 0.96$; $a = 50 - 0.96 \times 30 = 21.2$. Line: $\hat{y} = 21.2 + 0.96x$.

R² = 0.36 — only 36% of variance in $y$ is explained by $x$. Weak fit despite a "significant" correlation.

</details>

<details>
<summary>A regression of ice cream sales on temperature has R² = 0.85. Can you conclude temperature *causes* sales to increase?</summary>

No. R² measures association, not causation. A lurking variable (e.g., season/weather) could drive both. Only a controlled experiment can establish causation.

</details>

## Common Traps

- Extrapolating beyond the data range
- Interpreting $a$ when $x = 0$ is meaningless for the data
- Using regression on curved relationships
- Residuals always sum to zero — check it as a sanity test

## Connections

- [[Least Squares regression]] — assessing fit · [[More on Regression]] — inference
- [[Correlation]] — where $r$ comes from
- [[Maths/Pure/04 Calculus/08 Partial Differentiation/04.8 Partial Differentiation]] — the minimisation

**1-line takeaway:** Regression finds the best line through a scatterplot; R² tells you how much of the story that line tells.


**Up:** [[Regression_Index]] · [[Stats_Index]]

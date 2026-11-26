# Proportions and Chi-Square Tests

## Definition

Count data gets its own tests: **z-tests for proportions** compare observed rates against a claim, and **$\chi^2$ tests** compare whole tables of counts against expectation — goodness-of-fit ("does this die look fair?") and independence ("is preference related to gender?").

$$z = \frac{\hat{p}-p_0}{\sqrt{p_0(1-p_0)/n}} \qquad\qquad \chi^2 = \sum \frac{(O-E)^2}{E}$$

## The Intuition

The $\chi^2$ statistic is a **totalised surprise meter**: for every cell, square the miss $(O-E)^2$ (sign doesn't matter, big misses matter quadratically), scale by $E$ (missing by 10 matters more when you expected 5 than 5000), and add up. If the total surprise is larger than chance produces — checked against the $\chi^2$ curve with the right df — the model behind $E$ is wrong.

## The Toolkit

| Test | Statistic | df | Needs |
|------|-----------|----|-------|
| One proportion | $z$ | — | $np_0, n(1-p_0) \ge 10$ |
| Two proportions ($\hat{p}_1 - \hat{p}_2$) | $z$ (pooled SE under $H_0$) | — | same per group |
| Goodness-of-fit | $\chi^2$ | categories $- 1$ | all $E \ge 5$ |
| Independence ($r\times c$ table) | $\chi^2$ | $(r-1)(c-1)$ | all $E \ge 5$ |

Expected counts for independence: $E_{ij} = (\text{row}_i \times \text{col}_j)/n$.

## Method

1. Proportions: check the $\ge 10$ counts condition, compute $z$ with the $H_0$ SE (uses $p_0$, not $\hat{p}$).
2. $\chi^2$: build the expected table under $H_0$, check all $E \ge 5$, sum $(O-E)^2/E$, compare to $\chi^2_{\text{df}}$ at $\alpha$.
3. $\chi^2$ is always **upper-tail**: only huge surprise rejects; small values mean "fits fine".
4. For $2\times2$ tables, report the effect (difference in proportions) — $\chi^2$ alone says *whether*, never *how much*.

## Worked Examples

**Setup:** 280 of 500 voters support a policy. Claim: majority ($> 50\%$) support?

**Solution:** $H_0: p = 0.5$ vs $H_1: p > 0.5$. SE $= \sqrt{0.25/500} = 0.0224$; $z = (0.56-0.50)/0.0224 = 2.68$; one-sided $p \approx 0.0037$ → reject; majority supported.

**Key insight:** one-sided because the claim has a direction — pre-committed, not chosen after seeing 0.56.

**Setup:** Die rolled 60 times: faces come up $[8, 12, 11, 9, 7, 13]$. Fair?

**Solution:** $E = 10$ each. $\chi^2 = (4+4+1+1+9+9)/10 = 2.8$, df $= 5$; 5% critical value $11.07$ → nowhere near rejection. Fail to reject fairness.

**Key insight:** eyeball-"uneven" $(7$ vs $13)$ is routine wobble at $n = 60$ — $\chi^2$ quantifies exactly how unimpressive it is.

**Setup:** 200 patients, treatment vs recovery table. $\chi^2 = 6.9$, df $= 1$. Verdict?

**Solution:** Critical value $3.84$ at 5% → reject independence; treatment and recovery are associated. Next step the test can't do: *how large* the recovery gap is — compute the two rates.

**Key insight:** $\chi^2$ detects association, never causation or size — randomisation (for cause) and proportions (for size) complete the story.

## Common Traps

- $\chi^2$ on percentages or rates — it needs **raw counts**; $(O-E)^2/E$ is meaningless on pre-scaled numbers
- Expected counts below 5 — combine small categories or use Fisher's exact test instead
- Two-sided instincts on a one-sided $\chi^2$ — the test is inherently upper-tail; "different in either direction" is already built in
- Treating association as causation in observational tables — independence tests don't randomise
- Yates' continuity correction folklore — modern advice: usually unnecessary, costs power

## Connections

- [[Hypothesis Testing Fundamentals]] — errors, power, and $p$-value meaning
- [[Z Tests and T Tests]] — the continuous-data sibling; same four-step method
- [[Estimating a population proportion]] — the SE machinery, reused with $p_0$
- [[Correlation]] — association for continuous variables; $\chi^2$ independence is the categorical analogue


**Up:** [[Hypothesis Testing_Index]] · [[Stats_Index]]

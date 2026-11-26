# Hypothesis Testing Fundamentals

## Definition

A **hypothesis test** is a decision procedure: assume a default claim $H_0$ (the **null**), compute how surprising the data would be if $H_0$ were true (the **p-value**), and **reject** $H_0$ only if the surprise passes a pre-set bar $\alpha$ (the **significance level**).

$$H_0: \text{status quo (e.g. } \mu = \mu_0\text{)} \qquad H_1: \text{the challenger (e.g. } \mu \ne \mu_0\text{)}$$

$$\text{p-value} = P(\text{data this extreme or more} \mid H_0 \text{ true}) \quad \xrightarrow{\text{reject } H_0 \text{ if}} \quad p < \alpha$$

## The Intuition

A trial in court: the defendant ($H_0$) is **presumed innocent**. The prosecution presents evidence; conviction (reject $H_0$) requires proof **beyond reasonable doubt** ($\alpha = 0.05$). Acquittal is not proof of innocence — it is *failure to convict*, exactly "fail to reject $H_0$". And a guilty verdict is never certain: courts convict the innocent sometimes (**Type I error**), and free the guilty sometimes (**Type II error**).

## The Toolkit

| Quantity | Meaning | Controlled by |
|----------|---------|---------------|
| $\alpha$ | P(reject $H_0$ | $H_0$ true) — Type I rate | You, set before looking |
| $\beta$ | P(fail to reject | $H_1$ true) — Type II rate | Design ($n$, effect size) |
| Power $= 1-\beta$ | Chance of detecting a real effect | Larger $n$, larger effect, larger $\alpha$ |
| Test statistic | Standardised distance from $H_0$ (z, t, $\chi^2$…) | Test choice |
| Critical value | Statistic threshold matching $\alpha$ | $\alpha$ + distribution |

The four outcomes:

|  | $H_0$ true | $H_1$ true |
|---|---|---|
| **Reject $H_0$** | Type I error (prob $\alpha$) | Correct (prob = power) |
| **Fail to reject** | Correct | Type II error (prob $\beta$) |

## Method

1. State $H_0$ and $H_1$ (one-sided $>$ / $<$ if direction matters, two-sided $\ne$ otherwise) — **before** touching data.
2. Fix $\alpha$ (0.05 default) and pick the test ([[Z Tests and T Tests]] for means, [[Proportions and Chi Square Tests]] for counts).
3. Compute the statistic from the sample, convert to a p-value.
4. Reject $H_0$ iff $p < \alpha$; otherwise fail to reject. Report the statistic, df, $p$, and the conclusion in words.

## Worked Examples

**Setup:** A coin lands heads 61 times in 100 flips. Fair coin?

**Solution:** $H_0: p = 0.5$. SE $= \sqrt{0.5\cdot0.5/100} = 0.05$; $z = (0.61-0.50)/0.05 = 2.2$; two-sided $p \approx 0.028 < 0.05$ → reject fairness at 5%.

**Key insight:** the same 61 heads in 20 flips ($z = 0.98$, $p \approx 0.33$) would *not* reject — evidence scales with $\sqrt{n}$, which is why power grows with sample size.

**Setup:** A drug trial fails to reject $H_0$ ("no effect"). The headline says "drug proven useless."?

**Solution:** Wrong on two counts: failing to reject is not accepting $H_0$ (maybe the trial was underpowered — high $\beta$), and a single $p > 0.05$ says nothing about effect size. The correct read: "no statistically significant effect detected at this sample size."

**Key insight:** absence of evidence is not evidence of absence — check power before believing a null result.

## Common Traps

- $p = 0.03$ does **not** mean "3% chance $H_0$ is true" — it assumes $H_0$ true; it's $P(\text{data}\mid H_0)$, never $P(H_0\mid\text{data})$
- Saying "accept $H_0$" — the verdicts are *reject* or *fail to reject*, never accept
- $p$-hacking: testing 20 things at $\alpha = 0.05$ guarantees ~1 false hit on average — pre-register, or correct (Bonferroni: $\alpha/20$)
- Confusing statistical significance with practical importance — with $n = 10^6$, a meaningless 0.1% shift is "highly significant"
- Choosing one- vs two-sided *after* seeing the data — doubles the real false-positive rate

## Connections

- [[Z Tests and T Tests]] · [[Proportions and Chi Square Tests]] — the machinery
- [[Introduction]] — CIs and tests are duals: reject $\mu_0$ at 5% $\iff$ $\mu_0$ outside the 95% CI
- [[Estimating a population proportion]] — SE formulas reused here
- [[Sampling Methods]] · [[Bias in Sampling]] — a test on a biased sample tests the bias, not the claim


**Up:** [[Hypothesis Testing_Index]] · [[Stats_Index]]

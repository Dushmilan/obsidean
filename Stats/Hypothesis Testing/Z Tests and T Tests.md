# Z-Tests and T-Tests

## Definition

**z- and t-tests** decide claims about means by standardising the gap between sample and hypothesis: $z$ when the population SD $\sigma$ is **known** (or $n$ large), $t$ with $n-1$ degrees of freedom when $\sigma$ is **estimated** from the sample.

$$z = \frac{\bar{x}-\mu_0}{\sigma/\sqrt{n}} \qquad\qquad t = \frac{\bar{x}-\mu_0}{s/\sqrt{n}}, \;\; \mathrm{df} = n-1$$

## The Intuition

The statistic is a **signal-to-noise ratio**: numerator = how far the data strayed from $H_0$; denominator = how much wobble sampling alone produces. A $z$ of 2.5 says "the gap is 2.5 wobbles wide" — and wobbles that big happen by chance only ~1% of the time. The t-distribution is just z wearing a seatbelt: with small samples our noise estimate $s$ is itself noisy, so the tails get fatter (more humility, wider bars).

## The Toolkit

| Situation | Statistic | SE | df |
|-----------|-----------|----|----|
| One mean, $\sigma$ known | $z$ | $\sigma/\sqrt{n}$ | — |
| One mean, $\sigma$ unknown | $t$ | $s/\sqrt{n}$ | $n-1$ |
| Two independent means | $t$ (Welch) | $\sqrt{s_1^2/n_1 + s_2^2/n_2}$ | Welch approx |
| Paired differences | $t$ on $d_i$ | $s_d/\sqrt{n}$ | $n-1$ (pairs) |

Conditions every time: randomisation, independence of observations, and approximate normality of the *mean* (raw data normal, or $n \gtrsim 30$ via CLT).

## Method

1. Identify the design: one sample, two independent samples, or paired? $\sigma$ known or not?
2. Check conditions (random, independent, normal-enough).
3. Compute the statistic, look up $p$ (or compare against the critical value at $\alpha$).
4. Conclude in context with the effect size ($\bar{x} - \mu_0$), not just "reject".

## Worked Examples

**Setup:** Factory claims bulbs last $\mu_0 = 1000$h, $\sigma = 50$h known. Sample of 36 averages 985h. Evidence against the claim (two-sided, $\alpha = 0.05$)?

**Solution:** SE $= 50/\sqrt{36} = 8.33$; $z = (985-1000)/8.33 = -1.8$; two-sided $p \approx 0.072 > 0.05$ → fail to reject. The shortfall is real-looking but within sampling wobble.

**Key insight:** $\sigma$ known + decent $n$ → z-test; the verdict hinges on the SE, and $n = 36$ leaves the bar just out of reach.

**Setup:** 12 patients' blood pressure before/after a drug; mean drop $\bar{d} = 8$ mmHg, $s_d = 10$. Real effect?

**Solution:** Paired design → one-sample t on differences: SE $= 10/\sqrt{12} = 2.89$; $t = 8/2.89 = 2.77$, df $= 11$; two-sided $p \approx 0.018 < 0.05$ → reject "no effect".

**Key insight:** pairing kills between-patient noise — the same 12 people as two independent groups of 12 would have far less power. Design beats sample size.

**Setup:** $n = 12$, $s$ computed from data, and someone uses $z = 2$ as the 5% bar. Problem?

**Solution:** With df $= 11$ the two-sided 5% critical value is $t^* = 2.20$, not 1.96 — using z rejects too eagerly. Below ~30 observations with estimated $\sigma$, always t.

**Key insight:** z-with-$s$ is the classic small-sample false positive machine.

## Common Traps

- z-test with $s$ standing in for $\sigma$ at small $n$ — use t, fatter tails included free
- Two-sample t on paired data (or paired t on independent groups) — the SE formula must match the design
- Welch vs pooled df debates at unequal variances — Welch's is the safe default, never worse
- Forgetting the conditions — skew + tiny $n$ breaks the $p$-value's meaning, not just its precision
- Reading $t = 2.77$ as an effect size — it scales with $\sqrt{n}$; report $\bar{d}$ too

## Connections

- [[Hypothesis Testing Fundamentals]] — the decision framework this plugs into
- [[Proportions and Chi Square Tests]] — same logic, counts instead of means
- [[Introduction]] — every test here inverts to a CI ($\bar{x} \pm t^*\cdot\text{SE}$)
- [[Central Limit Theorem]] — why the mean is normal enough for all of this


**Up:** [[Hypothesis Testing_Index]] · [[Stats_Index]]

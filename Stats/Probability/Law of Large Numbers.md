# Law of Large Numbers

## Definition

For independent $X_1, X_2, \dots$ with common mean $\mu$ and finite variance, the sample mean converges **in probability** to $\mu$:

$$\lim_{n\to\infty} P\left(\left|\frac{X_1+\cdots+X_n}{n} - \mu\right| \ge \varepsilon\right) = 0$$

**Weak law** (Chebyshev bound): $P(|\bar{X}_n - \mu| \ge \varepsilon) \le \frac{\sigma^2}{n\varepsilon^2}$. The strong LLN guarantees convergence with probability 1.

## The Intuition

Flip a coin 10 times and get 8 heads — proportion 0.8, far from 0.5. Flip 10,000 times and the proportion hugs 0.5. The gap shrinks because early wild swings get *diluted* by the mass of later flips — not because the coin "remembers" and compensates. Independent flips have no memory.

**LLN vs CLT — the crucial distinction:**

| | LLN | CLT |
|---|-----|-----|
| **Says what** | Averages converge to $\mu$ | Distribution of means is normal |
| **Says how fast** | No (just "eventually") | Yes ($\sigma/\sqrt{n}$) |
| **Requires** | Finite variance | Finite variance + large $n$ |
| **Use for** | Justifying point estimates | Confidence intervals, hypothesis tests |

**Practical applications of LLN:**
- **Polling:** A sample of 1,000 people accurately estimates the opinions of millions
- **Insurance:** Insurers can predict average claims because large pools converge to the expected value
- **Casinos:** The house edge is small per game, but LLN guarantees profit over millions of bets
- **Quality control:** Average measurements from large samples approach the true process mean

## The Toolkit

| Result | Statement |
|--------|-----------|
| Weak LLN | $\bar{X}_n \xrightarrow{p} \mu$ |
| Strong LLN | $\bar{X}_n \xrightarrow{a.s.} \mu$ |
| Chebyshev bound | $P(|\bar{X}_n-\mu|\ge\varepsilon) \le \frac{\sigma^2}{n\varepsilon^2}$ |
| Consistency | $\hat{p} \to p$, $\bar{x} \to \mu$ with enough data |

## Derivation

Chebyshev's inequality $P(|X-\mu|\ge\varepsilon) \le \text{Var}(X)/\varepsilon^2$ applied to $\bar{X}_n$ (whose variance is $\sigma^2/n$) gives the weak-law bound directly. [Full derivations: [[Random Variables]]]

## Method

1. Use the LLN to justify estimating a parameter with a sample statistic.
2. Combine with the CLT for the *shape* of the fluctuation.
3. Spot the gambler's fallacy: past outcomes don't "owe" a correction.

## Worked Examples

**Setup:** Roll a die 600 times. How close to 3.5 is the average?

**Solution:** $\text{SE} = 1.71/\sqrt{600} \approx 0.07$ — the average will be about $3.5 \pm 0.07$.

**Key insight:** LLN says *why* it converges; CLT says *how fast and in what shape*.

---

**Setup:** A gambler says a losing streak is "due" to end.

**Solution:** Gambler's fallacy — independent games have no memory. The LLN dilutes the past; it never compensates it.

**Key insight:** LLN is about *many trials*, not individual outcomes — every flip is still 50/50.

---

**Setup:** A poll surveys 1,000 voters and finds 52% support Candidate A. The true population proportion is 50%. Is this reasonable?

**Solution:** SE = $\sqrt{0.52 \times 0.48 / 1000} \approx 0.016$. The poll result is within 2 SE of the truth — completely expected sampling variation.

**Key insight:** LLN guarantees that with enough voters sampled, the poll proportion approaches the true proportion. But "enough" depends on precision — halving the error requires 4× the sample.

---

**Setup:** A casino has a 1% house edge. After 100 bets of \$10 each, the casino expects to win \$10. After 1,000,000 bets?

**Solution:** Expected profit = \$10,000,000 × 0.01 = \$100,000. The LLN guarantees the casino's average profit per bet converges to 1%.

**Key insight:** The casino doesn't need to win every bet — it needs the LLN to work over millions of bets.

---

## Practice (try before peeking)

<details>
<summary>You flip a fair coin 400 times and get 220 heads. Is this evidence the coin is biased?</summary>

$H_0: p = 0.5$. SE = $\sqrt{0.5 \times 0.5 / 400} = 0.025$. $z = (0.55 - 0.5) / 0.025 = 2$. Two-sided $p \approx 0.046$ — borderline at $\alpha = 0.05$. Evidence is suggestive but not conclusive.

</details>

<details>
<summary>Why does a casino need millions of bets, not just thousands, to guarantee profit?</summary>

The LLN converges slowly. With $n$ bets, the expected profit is $n \times 0.01 \times \text{bet size}$, but the standard deviation of total profit is $\sqrt{n} \times \sigma$. The signal (profit) grows as $n$; noise grows as $\sqrt{n}$. You need $n$ large enough that signal dominates noise.

</details>

## Common Traps

- Confusing LLN (averages converge to the mean) with CLT (the *shape* of the fluctuation)
- Believing a short streak "must" balance — no compensation mechanism
- Forgetting finite variance is required
- Treating convergence as a guarantee for small samples

## Connections

- [[Central Limit Theorem]] — the companion theorem · [[Random Variables]]
- [[Introduction to Probability]] — long-run frequency
- [[Maths/Pure/04 Calculus/01 Limits Continuity/04.1 Limits Continuity]] — limits

**1-line takeaway:** The Law of Large Numbers guarantees that sample means converge to the true mean as $n$ grows — the foundation of all statistical estimation.


**Up:** [[Probability_Index]] · [[Stats_Index]]

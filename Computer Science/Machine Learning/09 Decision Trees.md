A decision tree classifies by asking a sequence of yes/no questions about features, exactly the way the game "20 Questions" narrows down an answer. Despite their simplicity, trees are the foundation of the most successful algorithms on tabular data — random forests and gradient boosting ([[10 Boosting]]) — so understanding how they greedily choose splits, why they overfit, and how pruning tames them is essential background for modern practice.

> [!intuition] The Intuition
> Diagnosing a car that won't start: "Does the engine crank? No → check battery. Yes → do you smell fuel? ..." Each question splits the space of possibilities into two smaller, purer sub-problems. Good mechanics ask high-information questions first ("does it crank?" eliminates half of all causes at once); bad ones ask trivia ("is the radio working?"). A decision tree learns from data *which questions split possibilities most cleanly* and in what order.

> [!math] The Math
> **The model.** Internal nodes test a feature ($x_j \leq t$?); branches carry outcomes; leaves carry predictions (majority class for classification, mean value for regression). Prediction = walk from root to leaf. The tree partitions feature space into axis-aligned rectangles; each rectangle (leaf) gets one prediction.
>
> **Choosing splits — entropy and information gain.** Measure node impurity with Shannon entropy:
>
> $$H(t) = -\sum_{c=1}^{K} p_c \log_2 p_c$$
>
> where $p_c$ is the fraction of class-$c$ samples at node $t$. Pure node (all one class): $H = 0$. Two-class coin-flip node: $H = 1$ bit, maximal. For a candidate split into left/right children with fractions $\alpha_L, \alpha_R$ of samples:
>
> $$\text{Gain} = H(\text{parent}) - \big[\alpha_L H(L) + \alpha_R H(R)\big]$$
>
> The greedy algorithm evaluates every feature × every threshold (sort values, consider midpoints), picks maximum Gain, recurses on children. Gini impurity $G(t) = 1 - \sum_c p_c^2$ is a computationally cheaper near-equivalent (no logarithms) and is CART's default; results rarely differ.
>
> **Stopping & overfitting.** Unconstrained growth drives training error to zero — each leaf can become pure by isolating individual points. That's memorization ([[05 Bias Variance and Overfitting]] in its purest form). Controls: `max_depth`, `min_samples_split` (don't split small nodes), `min_samples_leaf` (don't create tiny leaves), `min_impurity_decrease` (split must earn it).
>
> **Pruning.** Cost-complexity pruning formalizes the simplicity tradeoff:
>
> $$J_\gamma(T) = J_{\text{train}}(T) + \gamma\,|T|$$
>
> with $|T|$ the number of leaves. Grow full tree, then increase γ: subtrees collapse when their training-error reduction no longer justifies their leaf count; pick γ by cross-validation.
>
> **Worked example — hand-building a tiny tree.** 10 loan applicants: default (yes/no) by income and debts.
>
> | Income | Debts | Default |
> |--------|-------|---------|
> | low | low | no |
> | low | high | yes |
> | low | high | yes |
> | mid | low | no |
> | mid | low | no |
> | mid | high | yes |
> | high | low | no |
> | high | low | no |
> | high | high | no |
> | high | low | no |
>
> Parent impurity: 4 yes / 6 no → $H = -(0.4\log_2 0.4 + 0.6\log_2 0.6) ≈ 0.971$ bits.
> Candidate "Debts = high?" — high branch: 3y/1n → $H ≈ 0.811$; low branch: 1y/5n → $H ≈ 0.650$. Weighted: $0.4(0.811)+0.6(0.650)=0.714$. **Gain ≈ 0.257.**
> Candidate "Income = high?" — high branch: 0y/4n → $H=0$ (pure!); other: 4y/2n → $H=0.918$. Weighted: $0.4(0)+0.6(0.918)=0.551$. **Gain ≈ 0.420** ← wins.
> Root splits on income. Under "high income": all no — pure leaf. Under rest: 4y/2n, split on debts: high→3y/1n (predict yes), low→1y/5n (predict no). The algorithm discovered "high income is protective" purely from impurity arithmetic — no domain knowledge injected.
>
> **Worked example — regression tree sketch.** Predict apartment price by size. Root sorts sizes, tests thresholds; best split (say 60 m², Gain = largest variance drop) separates studios from family flats. Recursion continues within each side until `min_samples_leaf` stops it. Leaf predicts the mean price of its members; predictions form a staircase function — piecewise-constant, which is why single regression trees predict poorly at extrapolation and get boosted instead.
>
> **Why single trees lose to ensembles:** deep trees = high variance (retrain on slightly different sample → different structure entirely); shallow trees = high bias (can't express interactions). Individually weak, but as forest/boosting ensembles they dominate tabular ML — the subject of [[10 Boosting]]. Advantages trees keep even alone: interpretability (read rules off the paths), zero feature scaling required ([[11 Feature Engineering and Scaling]] explains why), native handling of mixed types and missing values.

> [!math] Mathematical Monks Deep Dive: CART Algorithm — Formal Steps
> **Splitting criterion (classification):** At node $t$ with $N_t$ samples, find feature $j$ and threshold $s$ that maximize:
> $$\Delta(t, j, s) = I(t) - \frac{N_{t_L}}{N_t}I(t_L) - \frac{N_{t_R}}{N_t}I(t_R)$$
> where $I$ is impurity (Gini or entropy).
>
> **Gini impurity:**
> $$G(t) = 1 - \sum_{c=1}^{K} p_c^2$$
> - Ranges from 0 (pure) to $1 - 1/K$ (maximal confusion for $K$ classes)
> - For binary: $G = 2p(1-p)$, max at $p = 0.5$
>
> **Entropy:**
> $$H(t) = -\sum_{c=1}^{K} p_c \log_2 p_c$$
> - Ranges from 0 to $\log_2 K$
> - For binary: $H = -p\log_2 p - (1-p)\log_2(1-p)$, max at $p = 0.5$
>
> **Gini vs entropy in practice:** Both produce nearly identical trees. Gini is faster (no logarithm). Entropy gives slightly more balanced trees when classes are imbalanced.
>
> **Regression trees:** Impurity = variance (MSE):
> $$I(t) = \frac{1}{N_t}\sum_{i \in t} (y^{(i)} - \bar{y}_t)^2$$
> Split criterion: maximize variance reduction. Leaf prediction: mean of training samples in that leaf.
>
> **Worked example — Gini calculation:**
> Node with 10 samples: 6 class A, 4 class B.
> - $p_A = 0.6, p_B = 0.4$
> - $G = 1 - (0.6^2 + 0.4^2) = 1 - (0.36 + 0.16) = 0.48$
>
> Split into:
> - Left: 5A, 1B → $G_L = 1 - (0.833^2 + 0.167^2) = 0.278$
> - Right: 1A, 3B → $G_R = 1 - (0.25^2 + 0.75^2) = 0.375$
> - Weighted: $0.6 \times 0.278 + 0.4 \times 0.375 = 0.317$
> - **Gini decrease: 0.48 - 0.317 = 0.163**
>
> **Regression tree worked example:**
> Data: [2, 5, 8, 10, 12] (size) → [150k, 200k, 350k, 400k, 450k] (price)
> - Try split at size = 6:
>   - Left: [150k, 200k] → mean = 175k, variance = 625
>   - Right: [350k, 400k, 450k] → mean = 400k, variance = 1667
>   - Weighted variance: $(2/5)(625) + (3/5)(1667) = 1250$
> - Original variance: 12960
> - **Variance reduction: 12960 - 1250 = 11710** ← large gain

> [!math] Mathematical Monks Deep Dive: Bagging — Formal Treatment
> **The variance problem:** Single deep tree has variance $\sigma^2$. Retrain on slightly different data → completely different tree structure. This is unstable.
>
> **Bootstrap:** Draw $n$ samples with replacement from $\mathcal{D}$. Each point has probability $(1 - 1/n)^n \approx e^{-1} \approx 0.368$ of NOT being in a given bootstrap sample. So ~36.8% are left out — **out-of-bag (OOB)** samples.
>
> **Bagging algorithm:**
> 1. For $b = 1$ to $B$:
>    - Draw bootstrap sample $\mathcal{D}^{(b)}$ from $\mathcal{D}$
>    - Train tree $T_b$ on $\mathcal{D}^{(b)}$
> 2. Predict: $\hat{y}(x) = \frac{1}{B}\sum_{b=1}^B T_b(x)$ (regression) or majority vote (classification)
>
> **Variance reduction math:**
> If $B$ trees have variance $\sigma^2$ and pairwise correlation $\rho$:
> $$\text{Var}\left(\frac{1}{B}\sum_{b=1}^B T_b\right) = \rho\sigma^2 + \frac{1-\rho}{B}\sigma^2$$
>
> - First term: **irreducible** — correlation between trees
> - Second term: **vanishes** as $B \to \infty$
> - Bagging helps when $\rho < 1$ (trees are somewhat different)
> - If $\rho = 1$ (identical trees), bagging does nothing
>
> **OOB error estimation:**
> For each point $x^{(i)}$, only use trees where $x^{(i)}$ was NOT in the bootstrap sample (~$B/3$ trees on average). Average their predictions. This is a nearly unbiased estimate of test error — no cross-validation needed.
>
> **OOB vs cross-validation:**
>
> | | OOB | k-Fold CV |
> |--|-----|-----------|
> | Extra computation | Zero | $k$× training cost |
> | Bias | Slightly higher | Lower |
> | Variance | Lower | Higher (depends on $k$) |
> | Used for | Quick estimate | Serious model selection |

> [!math] Mathematical Monks Deep Dive: Random Forests — Formal Treatment
> **Bagging's limitation:** Trees in a bagged ensemble still correlate — they all prefer the same strong features at the root. Correlation $\rho$ stays high → variance reduction plateaus.
>
> **Random forests' fix:** At each split, only consider a random subset of $m$ features out of $d$ total.
>
> **Feature subsampling:**
> - Classification: $m \approx \sqrt{d}$ (default in scikit-learn)
> - Regression: $m \approx d/3$
>
> **Why it works — decorrelation:**
> If the strongest feature dominates, every bagged tree picks it → high $\rho$. By hiding it from some splits, forced trees to use other features → more diverse trees → lower $\rho$ → lower ensemble variance.
>
> **Mathematical intuition:**
> Consider 2 features, one strong ($x_1$) and one weak ($x_2$):
> - Bagging: every tree uses $x_1$ at root → $\rho \approx 0.9$ → variance $\approx 0.9\sigma^2$
> - Random forest: each tree uses $x_1$ or $x_2$ → $\rho \approx 0.5$ → variance $\approx 0.5\sigma^2 + 0.5\sigma^2/B$
>
> **Feature importance (Mean Decrease in Impurity):**
> For each feature $j$, sum the impurity decrease across all splits using $j$, weighted by number of samples at that split:
> $$\text{Importance}(j) = \frac{1}{B}\sum_{b=1}^B \sum_{\text{nodes } t \text{ using } j} \frac{N_t}{N} \Delta I(t)$$
> Normalize to sum to 1. High importance = feature used often at high-impact splits.
>
> **OOB-based importance (permutation importance):**
> More reliable — for each tree, permute feature $j$ in OOB samples, measure accuracy drop. Average across trees. If accuracy drops a lot → feature matters.不受其他特征影响。
>
> **Random forest vs bagged tree:**
>
> | | Bagged Tree | Random Forest |
> |--|-------------|---------------|
> | Features per split | All $d$ | $m \approx \sqrt{d}$ |
> | Tree correlation | High ($\rho \approx 0.8$–$0.9$) | Low ($\rho \approx 0.3$–$0.5$) |
> | Variance | Moderate reduction | Large reduction |
> | Bias | Same as single tree | Same as single tree |
> | Best for | When features are few | When features are many |

> [!context] AI Context
> This file defines tree structure, derives entropy/information-gain/Gini split selection with a fully worked numeric example, covers stopping criteria and cost-complexity pruning, shows the axis-aligned-partition geometry, and sets up the variance story motivating ensembles next. Enriched with Mathematical Monks Ch 2 content: CART formal steps, bagging variance reduction math, and random forest decorrelation theory.

---
If you remember one thing: trees greedily maximize impurity reduction per split; unconstrained, they memorize (variance!); depth/pruning controls the bias-variance dial; ensembles fix what single trees lack.


**Up:** [[Machine Learning_Index]] · [[Computer-Science_Index]]

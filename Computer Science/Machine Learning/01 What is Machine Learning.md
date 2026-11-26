Machine Learning is programming by example: instead of hand-writing rules that map inputs to outputs, you show an algorithm many input–output pairs (or just raw inputs) and it tunes itself until its own internal rules reproduce the pattern. Arthur Samuel's 1959 definition still holds — "the field of study that gives computers the ability to learn without being explicitly programmed" — and Tom Mitchell's operational version tells you *what* learning means: a program improves its performance measure $T$ on task $P$ with experience $E$.

> [!intuition] The Intuition
> Traditional programming is teaching a child every single chess move in advance; machine learning is letting them play ten thousand games and improve from each one. Or: a spam filter written with `if` statements breaks the moment spammers change one word ("fr*ee v1agra"), while a spam filter trained on examples notices the shift on its own because it learned *what spam looks like statistically*, not a brittle list of keywords.

> [!math] The Math
> **The supervised learning setup.** You assume there is some unknown function $f$ mapping inputs to outputs, and you observe noisy samples of it:
>
> $$\mathcal{D} = \{(x^{(1)}, y^{(1)}), (x^{(2)}, y^{(2)}), \dots, (x^{(n)}, y^{(n)})\}, \quad y^{(i)} = f(x^{(i)}) + \varepsilon^{(i)}$$
>
> Your job: pick a hypothesis space $\mathcal{H}$ (a family of candidate functions) and find the $h \in \mathcal{H}$ that best generalizes — predicts well on data *not* in $\mathcal{D}$. Formally we minimize expected risk:
>
> $$R(h) = \mathbb{E}_{(x,y) \sim P(x,y)}[\ell(h(x), y)]$$
>
> but since $P$ is unknown, we minimize *empirical risk* — the average loss over training samples — and hope (via [[05 Bias Variance and Overfitting]]) the gap between them is small.
>
> $$\hat{h} = \arg\min_{h \in \mathcal{H}} \frac{1}{n}\sum_{i=1}^{n} \ell(h(x^{(i)}), y^{(i)})$$
>
> Every supervised algorithm you'll ever meet decomposes into four design choices:
>
> | Component | Question it answers | Examples |
> |-----------|--------------------|----------|
> | **Model** $\mathcal{H}$ | What family of functions? | Linear, trees, neural nets |
> | **Loss** $\ell$ | What does "wrong" cost? | MSE, cross-entropy |
> | **Optimizer** | How to search for the best parameters? | Gradient descent, tree-greedy split |
> | **Regularization** | Which candidates do we prefer when ties? | Penalties, depth limits, priors |
>
> **The three paradigms:**
>
> | Paradigm | Training signal | Task examples |
> |----------|----------------|---------------|
> | **Supervised** | Labeled pairs $(x, y)$ | Price prediction, spam vs. ham, tumor classification |
> | **Unsupervised** | No labels — find structure | Clustering, dimensionality reduction |
> | **Reinforcement** | Delayed reward from actions | Game playing, robotics |
>
> Regression vs. classification is about the *type* of output: continuous ($y \in \mathbb{R}$, e.g., house price) vs. categorical ($y \in \{1,\dots,K\}$, e.g., digit 0–9). The same machinery applies; only the loss changes ([[04 Loss Functions]] in DL covers this deeply).
>
> **Worked example — spotting the components:** "Predict tomorrow's electricity demand from temperature, day-of-week, and past demand." Task $T$: predict demand. Experience $E$: historical daily records. Performance $P$: mean absolute error on held-out future days. Model choice: start linear ([[02 Linear Regression]]). Loss: squared error because demand errors are roughly symmetric and Gaussian-ish. Optimizer: gradient descent or closed form. This decomposition habit — naming all four components before coding — is what separates practitioners who debug models from those who merely run them.
>
> **Worked example — why not program the rules?** Suppose you try rule-based house pricing: price = 5000 × bedrooms + 200 × sqm + ... You'll tune constants forever and miss interactions (a bedroom matters more in the city center). With ML, you fit $w_1(\text{bedrooms}) + w_2(\text{sqm}) + w_3(\text{bedrooms} \times \text{city-center}) + b$ from data and the coefficients *discover themselves*. The catch: you've traded writing rules for curating data, and your model inherits every bias your data contains.
>
> **Parametric vs. non-parametric:** Parametric models (linear regression, neural nets) fix the number of parameters in advance — learning means setting values. Non-parametric models (k-NN, trees) grow complexity with data — learning can mean memorizing structure. This distinction drives the bias-variance behavior you'll meet in [[05 Bias Variance and Overfitting]].

> [!math] Mathematical Monks Deep Dive: Generative vs Discriminative
> **The core question:** Given input $x$ and label $y$, which do you model?
>
> | Approach | Models | Learns | Examples |
> |----------|--------|--------|----------|
> | **Discriminative** | $p(y \mid x)$ | Decision boundary directly | Logistic regression, SVM, neural nets |
> | **Generative** | $p(x, y)$ or $p(x \mid y) \cdot p(y)$ | How each class generates data | Naive Bayes, Gaussian DA, HMMs |
>
> **The math:** Bayes' theorem connects them:
> $$p(y \mid x) = \frac{p(x \mid y)\,p(y)}{p(x)}$$
>
> A generative model learns the numerator $p(x \mid y) \cdot p(y)$ and normalizes. A discriminative model skips that and learns $p(y \mid x)$ directly. Same target, different path.
>
> **Decision boundary geometry:**
>
> | | Generative | Discriminative |
> |--|------------|----------------|
> | Boundary shape | Curved (models each class's density) | Direct (linear or nonlinear) |
> | With small data | Better (density estimation is regularized by structure) | Worse (boundary is underdetermined) |
> | With large data | Worse (wastes capacity modeling irrelevant $p(x)$) | Better (focuses on boundary) |
> | Can generate new samples? | Yes | No |
> | Handles missing features? | Naturally (marginalize) | Needs imputation |
>
> **Worked example — 1D classification:**
> Class 0: $x \sim \mathcal{N}(0, 1)$, Class 1: $x \sim \mathcal{N}(2, 1)$, prior $p(y=0) = p(y=1) = 0.5$.
>
> Generative path: learn $p(x \mid y=0) = \mathcal{N}(0,1)$, $p(x \mid y=1) = \mathcal{N}(2,1)$. At $x = 0.8$:
> $$p(y=0 \mid x) = \frac{p(x \mid 0) \cdot 0.5}{p(x)} = \frac{0.289}{0.289 + 0.220} \approx 0.567$$
> Decision boundary at $x = 1$ (where Gaussians cross).
>
> Discriminative path: learn $w, b$ such that $\sigma(wx + b)$ outputs probability. Gets the same boundary, never computes densities.
>
> **When generative wins:** Text classification (Naive Bayes with 1000 features, tiny dataset), speech recognition (HMMs), medical diagnosis (need to model "what does a healthy patient look like?").
>
> **When discriminative wins:** Abundant data, complex boundaries, pure prediction accuracy matters.

> [!math] Mathematical Monks Deep Dive: k-Nearest Neighbors
> **The simplest non-parametric classifier.** No training phase at all — just store the dataset. At prediction time, find the $k$ closest training points to $x$, vote.
>
> **Algorithm:**
> 1. Store $\mathcal{D} = \{(x^{(1)}, y^{(1)}), \dots, (x^{(n)}, y^{(n)})\}$
> 2. Given new $x$, compute $d(x, x^{(i)})$ for all $i$
> 3. Sort, take $k$ nearest neighbors $\mathcal{N}_k(x)$
> 4. Predict: $\hat{y} = \arg\max_c \sum_{i \in \mathcal{N}_k(x)} \mathbb{1}[y^{(i)} = c]$
>
> **Distance metrics:**
>
> | Metric | Formula | When to use |
> |--------|---------|-------------|
> | Euclidean | $d = \sqrt{\sum_j (x_j - x_j')^2}$ | Continuous features, isotropic scales |
> | Manhattan | $d = \sum_j \|x_j - x_j'\|$ | High-dimensional, sparse features |
> | Minkowski | $d = (\sum_j \|x_j - x_j'\|^p)^{1/p}$ | Generalizes both (p=2: Euclidean, p=1: Manhattan) |
> | Cosine | $d = 1 - \frac{x \cdot x'}{\|x\| \|x'\|}$ | Text, high-dim, care about direction not magnitude |
>
> **Weighted k-NN:** Give closer neighbors more vote:
> $$\hat{y} = \arg\max_c \sum_{i \in \mathcal{N}_k(x)} w_i \cdot \mathbb{1}[y^{(i)} = c], \quad w_i = \frac{1}{d(x, x^{(i)}) + \epsilon}$$
>
> **Curse of dimensionality:** As $d$ grows, all points become equidistant. In $d$ dimensions with uniform data in $[0,1]^d$:
> $$\frac{d_{\max} - d_{\min}}{d_{\min}} \to 0 \quad \text{as } d \to \infty$$
> The nearest neighbor isn't actually "near" — it's just the least far. k-NN breaks down above ~20–30 features without dimensionality reduction.
>
> **Choosing $k$:**
> - $k = 1$: zero bias, maximum variance (memorizes noise)
> - $k = n$: always predicts majority class (maximum bias, zero variance)
> - Sweet spot: $k \approx \sqrt{n}$ as a starting heuristic, tune by cross-validation
> - Odd $k$ avoids ties in binary classification
>
> **Computational cost:** Brute force is $O(nd)$ per query — too slow for large $n$. Solutions: KD-trees ($O(d \cdot 2^d)$ build, $O(d \cdot \log n)$ query for small $d$), ball trees, approximate nearest neighbor (ANN) via locality-sensitive hashing.

> [!math] Mathematical Monks Deep Dive: Variations on Supervised and Unsupervised
> **Semi-supervised learning:** You have $n_l$ labeled + $n_u$ unlabeled points ($n_u \gg n_l$). Core assumption: points near each other in feature space share labels (manifold assumption). Methods:
> - Self-training: train on labeled, predict pseudo-labels for unlabeled, retrain
> - Label propagation: spread labels through a graph where edges = similarity
> - MixMatch, FixMatch (modern): strong augmentation + consistency regularization
>
> **Self-supervised learning:** Create your own labels from structure in unlabeled data. Examples:
> - BERT: predict masked word from context
> - GPT: predict next token
> - Contrastive learning: similar pairs vs dissimilar pairs
>
> The "pre-train + fine-tune" paradigm: learn general representations on massive unlabeled data, then fine-tune on small labeled data for your specific task.
>
> **Multi-task learning:** Train one model on multiple related tasks simultaneously. Shared layers learn general representations; task-specific heads specialize. Example: one encoder, separate heads for NER, sentiment, and similarity.
>
> **Active learning:** Model chooses which unlabeled points to request labels for — picks the most uncertain ones, reducing labeling cost.

> [!context] AI Context
> This file defines ML operationally, sets up the notation $(x^{(i)}, y^{(i)})$, empirical risk, and the model/loss/optimizer/regularization decomposition used across this whole sub-vault. It's the vocabulary note — everything later refers back to it. Enriched with Mathematical Monks Ch 1 content: generative vs discriminative models, k-NN full algorithm, and variations on supervised/unsupervised learning.

---
If you remember one thing: ML is *empirical risk minimization under a chosen hypothesis class* — every famous algorithm is just a different answer to those four component questions.


**Up:** [[Machine Learning_Index]] · [[Computer-Science_Index]]

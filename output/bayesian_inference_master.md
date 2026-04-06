# Bayesian Inference and Computation - Master Learning System

> Module sources: all files in ` Bayesian Inference and Computation/`, including core lecture notes (`4BIC_lecture_note_Billy (1).pdf`), lecture slides, weekly problems and solutions, and assignments.

---

## Extracted Syllabus (From Repository)

## A. Core Theory Flow (Lecture Notes)
1. Practicalities, module aims, assessment, common distributions
2. Fundamentals of Bayesian inference
   - Statistical inference
   - Frequentist perspective
   - Bayesian probability
   - Conditional probability and exchangeability
   - Bayes' theorem
3. Programming in R
   - random numbers, loops, functions, coding practice
4. Bayesian inference models
   - Binomial, Exponential, Normal
   - Reporting posterior conclusions
   - Hierarchical models
   - Prediction (posterior predictive)
   - Non-informative priors
   - Bernstein-von Mises theorem
5. Sampling methods
   - inverse transform, rejection, ziggurat
6. MCMC
   - Markov-chain properties
   - Metropolis-Hastings
   - Gibbs
   - Metropolis-within-Gibbs
   - diagnostics and tuning
7. Advanced computation
   - Gaussian processes
   - Data augmentation
   - Approximate Bayesian Computation (ABC)

## B. Weekly Problems/Solutions Themes
- Chapter 1 foundational probability and Bayes reasoning
- Conjugate inference and posterior derivations
- Inverse transform and rejection sampling construction
- MCMC design and acceptance probabilities
- Data augmentation for missing/censored observations
- GP covariance-function exercises

## C. Assignment Themes
- Assignment 1: Bootstrap resampling with paired design
- Assignment 2: Sampling algorithms + Monte Carlo volume estimation
- Assignment 3: Bradley-Terry-style comparative judgement model with MCMC

---

# 1) FOUNDATION (FROM ZERO)

## 1.1 Why Bayesian inference exists
Classical statistics asks:
> "If \(\theta\) were fixed and we repeated sampling forever, what would happen to estimators?"

Bayesian statistics asks:
> "Given what I know before data and what I observed now, what should I believe about \(\theta\)?"

So the Bayesian framework is a **coherent belief-updating system under uncertainty**.

## 1.2 Intuition in one picture
- Prior \(\pi(\theta)\): what was plausible before data.
- Likelihood \(\pi(y\mid\theta)\): how compatible data are with each \(\theta\).
- Posterior \(\pi(\theta\mid y)\): updated plausibility after data.

Bayes rule (kernel form):
\[
\pi(\theta\mid y)\propto \pi(y\mid\theta)\pi(\theta).
\]

## 1.3 Finance applications
- **Risk models:** posterior on volatility/tail parameters.
- **Trading signal calibration:** posterior over alpha strength.
- **Execution uncertainty:** posterior predictive for fills/slippage.
- **Portfolio risk:** hierarchical pooling across assets/sectors.
- **Model-risk control:** prior sensitivity analysis.

---

# 2) CORE THEORY

## 2.1 Probability, conditional probability, and Bayes theorem
From definition:
\[
\pi(\theta\mid y)=\frac{\pi(\theta,y)}{\pi(y)},
\qquad
\pi(y\mid\theta)=\frac{\pi(\theta,y)}{\pi(\theta)}.
\]
Rearrange joint density:
\[
\pi(\theta,y)=\pi(y\mid\theta)\pi(\theta),
\]
hence
\[
\pi(\theta\mid y)=\frac{\pi(y\mid\theta)\pi(\theta)}{\pi(y)},
\quad
\pi(y)=\int \pi(y\mid\theta)\pi(\theta)d\theta.
\]

Why denominator matters: it normalizes posterior to integrate to 1.

---

## 2.2 Exchangeability and de Finetti intuition
Exchangeability means the joint distribution is invariant under permutations of labels:
\[
\pi(y_1,\dots,y_n)=\pi(y_{\sigma(1)},\dots,y_{\sigma(n)}).
\]

It is weaker than i.i.d. but often enough to justify latent-parameter models.

Informal de Finetti insight:
- Exchangeable sequence behaves like a mixture of i.i.d. sequences,
- Mixture parameter is precisely Bayesian latent \(\theta\),
- This gives philosophical coherence to priors on parameters.

---

## 2.3 Conjugate Bayesian inference

### 2.3.1 Binomial-Beta
Data: \(Y\mid p\sim\text{Bin}(n,p)\), prior \(p\sim\text{Beta}(\alpha,\beta)\).

Likelihood kernel:
\[
\pi(y\mid p)\propto p^y(1-p)^{n-y}.
\]
Prior kernel:
\[
\pi(p)\propto p^{\alpha-1}(1-p)^{\beta-1}.
\]
Posterior kernel:
\[
\pi(p\mid y)\propto p^{y+\alpha-1}(1-p)^{n-y+\beta-1},
\]
so
\[
p\mid y\sim\text{Beta}(\alpha+y,\beta+n-y).
\]

### 2.3.2 Exponential-Gamma
If \(Y_i\mid\lambda\stackrel{iid}\sim\text{Exp}(\lambda)\), prior \(\lambda\sim\Gamma(\alpha,\beta)\), then
\[
\pi(\lambda\mid y)\propto \lambda^{n+\alpha-1}e^{-\lambda(\beta+\sum y_i)},
\]
thus
\[
\lambda\mid y\sim\Gamma(\alpha+n,\beta+\textstyle\sum y_i).
\]

### 2.3.3 Normal likelihood (known variance), Normal prior
\[
Y_i\mid\mu\sim N(\mu,\sigma^2),\quad \mu\sim N(\mu_0,\tau_0^2).
\]
Posterior is Normal with
\[
\tau_n^2=\left(\frac{n}{\sigma^2}+\frac{1}{\tau_0^2}\right)^{-1},
\qquad
\mu_n=\tau_n^2\left(\frac{n\bar y}{\sigma^2}+\frac{\mu_0}{\tau_0^2}\right).
\]

Interpretation: weighted average of prior mean and sample mean by precisions.

---

## 2.4 Posterior summaries and credible intervals
Given posterior \(\pi(\theta\mid y)\):
- Posterior mean: \(\mathbb E[\theta\mid y]\),
- Posterior median,
- MAP: \(\arg\max\pi(\theta\mid y)\),
- Credible interval \([a,b]\) with
\[
\Pr(a\le\theta\le b\mid y)=1-\alpha.
\]

Important exam distinction:
- Frequentist CI: random interval, fixed parameter.
- Bayesian credible interval: fixed interval after data, random parameter under posterior.

---

## 2.5 Posterior predictive distribution
For new observation \(\tilde y\):
\[
\pi(\tilde y\mid y)=\int \pi(\tilde y\mid\theta)\pi(\theta\mid y)d\theta.
\]

This averages model predictions across posterior uncertainty in \(\theta\), avoiding overconfidence from plug-in estimates.

---

## 2.6 Non-informative and Jeffreys priors
Uniform priors are not parameterization invariant.
Jeffreys prior:
\[
\pi_J(\theta)\propto \sqrt{I(\theta)},
\]
where \(I(\theta)\) is Fisher information.

Reason: under smooth one-to-one transform \(\psi=h(\theta)\), Jeffreys prior transforms consistently.

---

## 2.7 Bernstein-von Mises theorem (high-level)
Under regularity and large \(n\), posterior often approximates normal:
\[
\pi(\theta\mid y)\approx N\big(\hat\theta_{MLE},\ [nI(\theta_0)]^{-1}\big).
\]
Meaning: prior influence fades asymptotically; Bayesian and frequentist inferences converge in regular models.

---

## 2.8 Sampling algorithms

### 2.8.1 Inverse transform
For CDF \(F\), if \(U\sim U(0,1)\), then
\[
X=F^{-1}(U)
\]
has CDF \(F\).

### 2.8.2 Rejection sampling
Choose proposal \(g\), constant \(M\) s.t. \(\pi(x)\le Mg(x)\).
Algorithm:
1. Sample \(X\sim g\), \(U\sim U(0,1)\).
2. Accept if
\[
U\le \frac{\pi(X)}{Mg(X)}.
\]
Acceptance rate \(=1/M\) (idealized), so tighter envelope means better efficiency.

### 2.8.3 Ziggurat (concept)
Piecewise envelope (typically rectangles) for fast generation from symmetric heavy-use targets (e.g., normal/exponential variants).

---

## 2.9 Markov Chain Monte Carlo (MCMC)

### 2.9.1 Markov chain basics
Transition kernel \(P(\theta,\cdot)\), stationary distribution \(\pi\) if
\[
\pi(A)=\int \pi(d\theta)P(\theta,A).
\]
Ergodicity gives long-run averages:
\[
\frac1N\sum_{i=1}^N f(\theta^{(i)})\to \mathbb E_\pi[f(\theta)].
\]

### 2.9.2 Metropolis-Hastings
Proposal \(q(\theta'\mid\theta)\), acceptance
\[
\alpha(\theta,\theta')=
\min\left(1,
\frac{\pi(\theta'\mid y)q(\theta\mid\theta')}{\pi(\theta\mid y)q(\theta'\mid\theta)}
\right).
\]
For symmetric random walk proposals, \(q\)-ratio cancels.

### 2.9.3 Gibbs sampling
If full conditionals are tractable:
\[
\theta_1\sim\pi(\theta_1\mid\theta_2,\dots,y),\quad
\theta_2\sim\pi(\theta_2\mid\theta_1,\dots,y),\dots
\]
Each step accepted with probability 1 (special MH case).

### 2.9.4 Metropolis-within-Gibbs
When some full conditionals are unavailable, perform MH update inside Gibbs cycle for those blocks.

### 2.9.5 Diagnostics and tuning
- Trace plots,
- Autocorrelation,
- Effective sample size,
- Burn-in,
- Proposal scale tuning,
- Multiple-chain consistency checks.

---

## 2.10 Advanced computation

### Gaussian Processes (GP)
Prior over functions:
\[
f\sim GP(m,k).
\]
Any finite vector \((f(x_1),...,f(x_n))\) is multivariate normal with covariance from kernel \(k\).

### Data augmentation
Introduce latent/missing variables to make conditionals simpler and sampling easier.

### Approximate Bayesian Computation (ABC)
Likelihood-free method:
1. Sample \(\theta\sim\pi(\theta)\),
2. Simulate pseudo-data,
3. Accept if summary-distance \(\le\epsilon\).

Trade-off: small \(\epsilon\) increases accuracy, decreases acceptance.

---

# 3) WORKED EXAMPLES

## Example 1 (Basic): Binomial-Beta posterior
Observed \(y=3\) bots in \(n=200\), prior \(p\sim\text{Unif}(0,1)=\text{Beta}(1,1)\).

Posterior:
\[
p\mid y\sim\text{Beta}(4,198).
\]
Posterior mean:
\[
\mathbb E[p\mid y]=\frac{4}{202}\approx0.0198.
\]
MAP (since \(\alpha,\beta>1\)):
\[
\frac{\alpha-1}{\alpha+\beta-2}=\frac{3}{200}=0.015.
\]

Interpretation: plausible bot rate is low but nonzero; posterior gives uncertainty band directly.

---

## Example 2: Exponential-Gamma posterior
Data from claim times, \(n=10\), \(\sum y_i=95\), prior \(\lambda\sim\Gamma(2,1)\).
Then
\[
\lambda\mid y\sim\Gamma(12,96).
\]
Posterior mean \(=12/96=0.125\) claims-per-month rate.

Posterior predictive for next waiting time \(\tilde y\):
\[
\pi(\tilde y\mid y)=\int \lambda e^{-\lambda\tilde y}\pi(\lambda\mid y)d\lambda,
\]
which evaluates to Lomax/Pareto-II style form (heavy right tail relative to plug-in exponential).

---

## Example 3: Normal-Normal conjugacy derivation
Given formulas in Section 2.3.3, posterior variance shrinks with \(n\):
\[
\tau_n^2=\Big(\frac{n}{\sigma^2}+\frac{1}{\tau_0^2}\Big)^{-1}\downarrow 0.
\]

Limit insight: with large data, posterior mean approaches sample mean and prior is dominated.

---

## Example 4: Inverse transform sampling (from sheet themes)
Target CDF \(F(y)=y^4/4^4\) on \([0,4]\). If \(U\sim U(0,1)\):
\[
Y=4U^{1/4}
\]
samples this distribution.

Check:
\[
\Pr(Y\le y)=\Pr(U\le (y/4)^4)=(y/4)^4=F(y).
\]

---

## Example 5: MH random-walk for geometric model posterior
Posterior kernel for \(p\in(0,1)\):
\[
\pi(p\mid y)\propto p^{N+\alpha-1}(1-p)^{\sum y_i-N+\beta-1}.
\]
Proposal: \(p'\sim U[p-\epsilon,p+\epsilon]\) with boundary rejection.
Acceptance:
\[
\alpha=\min\left(1,\frac{\pi(p'\mid y)}{\pi(p\mid y)}\right)
\]
(symmetric proposal).

---

## Example 6 (Assignment-style): Comparative judgement MCMC
Model from Assignment 3:
\[
\text{logit}(\pi_{ij})=\lambda_i-\lambda_j,
\quad Y_{ij}\sim\text{Bin}(n_{ij},\pi_{ij}),
\quad \lambda_1=0,
\quad \lambda_k\sim N(0,\sigma^2),\ k=2,\dots,28.
\]

Posterior kernel:
\[
\pi(\lambda\mid y)\propto
\prod_{i<j}\pi_{ij}^{y_{ij}}(1-\pi_{ij})^{n_{ij}-y_{ij}}
\times
\prod_{k=2}^{28}\exp\left(-\frac{\lambda_k^2}{2\sigma^2}\right).
\]

Use block or component-wise MH (or MwG). Report:
- trace plots,
- posterior means/ranks of wards,
- uncertainty intervals.

---

# 4) GUIDED PRACTICE (FROM REPO PROBLEM SHEETS)

## 4.1 Foundations and conjugacy

### Practice Q1
From `problems2_week2`: derive MLE and posterior for geometric parameter with Beta prior.

**Expected full solution steps**
1. Write likelihood product,
2. take log and derive MLE,
3. multiply by prior,
4. identify Beta kernel,
5. compare posterior mean vs MLE and discuss \((\alpha,\beta)\).

**Common mistake**: dropping support \(p\in(0,1)\).

---

## 4.2 Sampling algorithms

### Practice Q2
From `problems4_week3`: derive CDF, invert CDF, build inverse-transform sampler.

**Examiner expectation**: explicit monotonicity/support checks and correctly transformed Jacobian if needed.

### Practice Q3
Construct rejection sampler for half-normal and optimize envelope constant \(M\).

**Common mistake**: forgetting acceptance probability must be \(\le1\) for all \(x\).

---

## 4.3 MCMC design and validation

### Practice Q4
From `problems5_week8` / `problems5_week9`: design MH or Gibbs for Pareto-type posteriors.

Checklist:
- target kernel,
- proposal choice and support handling,
- acceptance ratio derivation,
- burn-in and diagnostics,
- mixing discussion.

### Practice Q5
From `problems6_week10`: observed vs complete-data likelihood and augmentation.

Expected structure:
1. identify latent variable,
2. derive full conditionals,
3. produce Gibbs cycle,
4. justify ergodicity assumptions informally.

---

## 4.4 GP and covariance practice

### Practice Q6
From `problems6_week11`: show products of covariance functions remain covariance functions.

Core proof method:
- PSD closure under elementwise (Hadamard) product for covariance matrices generated at finite sets,
- induction for repeated products.

---

# 5) ADVANCED INSIGHTS

## 5.1 Fast intuition tools
- Prior = regularizer you can interpret.
- Likelihood = data compatibility score.
- Posterior = compromise weighted by information strength.
- Predictive distribution = posterior averaged forecasts.

## 5.2 Prior sensitivity discipline
Always test at least three priors:
1. weakly informative,
2. domain-informed,
3. reference/Jeffreys-inspired.

Compare posterior shifts in key decisions.

## 5.3 MCMC shortcut heuristics
- Acceptance too high (>0.6 in RWMH): step too small, high autocorrelation.
- Acceptance too low (<0.1): step too large, chain sticky.
- In 1D/low-dim random walk, rough practical target often around 0.2-0.4.

## 5.4 Cross-topic links
- Conjugacy teaches algebraic pattern recognition used in full conditionals.
- Rejection/inverse transform build intuition for MCMC acceptance mechanisms.
- Bernstein-von Mises explains why asymptotic CI and credible intervals can numerically align in regular regimes.

---

# 6) EXAM STRATEGY

## 6.1 Topic priority ranking
1. Bayes theorem and posterior derivation mechanics
2. Conjugate families (Beta-Binomial, Gamma-Exponential/Poisson, Normal-Normal)
3. Posterior summaries and credible intervals
4. Sampling algorithms (inverse/rejection)
5. MCMC (MH, Gibbs, diagnostics)
6. Non-informative priors and Jeffreys invariance
7. Posterior predictive and GP basics

## 6.2 Typical exam patterns
- "Derive posterior up to proportionality and identify distribution."
- "Construct MCMC sampler; derive acceptance probability."
- "Compare Bayesian and frequentist interpretation."
- "Compute/interpret predictive distribution."
- "Discuss prior choice and sensitivity."

## 6.3 Time allocation method
- First pass: mark easy derivations and formulaic questions.
- Second pass: medium MCMC design questions.
- Final pass: conceptual/interpretation and consistency checks.

## 6.4 Common mistakes to avoid
- Confusing posterior kernel with normalized density.
- Missing prior support constraints.
- Mixing rate/scale parameterizations for Gamma.
- Writing Gibbs updates without deriving full conditionals.
- Presenting chain output without diagnostics.

---

# 7) SUMMARY SHEETS

## 7.1 Formula sheet

### Bayes theorem
\[
\pi(\theta\mid y)=\frac{\pi(y\mid\theta)\pi(\theta)}{\int \pi(y\mid\theta)\pi(\theta)d\theta}.
\]

### Conjugate updates
- Binomial-Beta:
\[
\text{Beta}(\alpha,\beta)\to\text{Beta}(\alpha+y,\beta+n-y).
\]
- Poisson/Exponential with Gamma prior:
\[
\Gamma(\alpha,\beta)\to\Gamma(\alpha+\text{count},\beta+\text{exposure/sum}).
\]
- Normal mean (known variance):
\[
\tau_n^2=\left(\frac{n}{\sigma^2}+\frac1{\tau_0^2}\right)^{-1},
\quad
\mu_n=\tau_n^2\left(\frac{n\bar y}{\sigma^2}+\frac{\mu_0}{\tau_0^2}\right).
\]

### Posterior predictive
\[
\pi(\tilde y\mid y)=\int \pi(\tilde y\mid\theta)\pi(\theta\mid y)d\theta.
\]

### MH acceptance
\[
\alpha=\min\left(1,\frac{\pi(\theta'\mid y)q(\theta\mid\theta')}{\pi(\theta\mid y)q(\theta'\mid\theta)}\right).
\]

### Jeffreys prior
\[
\pi_J(\theta)\propto\sqrt{I(\theta)}.
\]

## 7.2 Quick revision bullets
- Always derive posterior as likelihood x prior, then identify kernel.
- State support for every variable/parameter.
- For MCMC answers: target, proposal/full conditionals, acceptance, diagnostics.
- For interpretation questions: credible interval = posterior probability statement.

## 7.3 Last-day checklist
- Can you derive each conjugate posterior without notes?
- Can you write MH and Gibbs pseudocode from memory?
- Can you explain why Jeffreys prior is invariant?
- Can you interpret trace plot and autocorrelation quickly?

---

## Repository alignment note
This master file integrates all major themes found in lecture notes, slide decks, problem sheets, weekly solutions, and assignments in the repository, with explicit exam-practice orientation.

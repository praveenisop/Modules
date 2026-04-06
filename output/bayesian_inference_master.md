# Bayesian Inference and Computation - Master Learning System (Gold Medal Track)

> Source basis: all files in ` Bayesian Inference and Computation/`:
> lecture notes, slide decks, assignments, weekly problems, and weekly solutions.
> This document is written for first-time learning with step-by-step derivations.

---

## Complete Source Coverage Ledger (No topic skipped)

### Core lecture-note chapters covered in full
1. Fundamentals of Bayesian inference
2. Programming in R
3. Bayesian inference models (Binomial, Exponential, Normal, hierarchical, predictive)
4. Sampling (inverse transform, rejection, ziggurat)
5. MCMC (Markov chains, MH, Gibbs, MwG, diagnostics)
6. Advanced computation (GP, data augmentation, ABC)

### Additional slide-pack themes integrated
- Conditional probability, exchangeability, de Finetti intuition
- Bayes theorem derivation and interpretation
- Posterior summaries and credible intervals
- Jeffreys prior and invariance
- Practical MCMC tuning

### Weekly/assessment materials integrated
- Problem sheets: chapters/week 1,2,3,4,5,6,7,8,9,10,11 streams
- Solutions for corresponding weeks
- Assignment 1: bootstrap resampling
- Assignment 2: sampling algorithms
- Assignment 3: comparative judgement model and MCMC

---

## 1) Foundation Building (from zero level)

### 1.1 Why Bayesian inference exists

In statistics, you often need to infer unknown quantities from limited data.
Frequentist methods treat parameters as fixed constants.
Bayesian methods treat uncertainty about parameters probabilistically.

Bayesian reasoning answers:
> Given what I believed before data, and what I observed now, what should I believe now?

### 1.2 Intuition before equations

Bayesian workflow is a three-part update cycle:

1. Prior: what seemed plausible before seeing data.
2. Likelihood: how compatible data are with each parameter value.
3. Posterior: updated plausibility after combining both.

Analogy: map navigation.
- Prior = your initial belief about route.
- Likelihood = traffic evidence now.
- Posterior = revised best route.

### 1.3 Real-world relevance in finance/data science

- Updating volatility beliefs after new returns.
- Estimating default probabilities with sparse events.
- Hierarchical pooling across sectors or instruments.
- Uncertainty-aware risk forecasts using posterior predictive distributions.
- MCMC estimation in latent risk and rating models.

### 1.4 What first-time learners must internalize

- Bayesian inference is not just "prior x likelihood" memorization.
- It is a coherent probability model over unknowns.
- Every term in Bayes formula has interpretation.
- Computation is part of theory, not an optional add-on.

---

## 2) Core Theory (layered explanation)

### 2.1 Bayes theorem from conditional probability

Start from definitions:

$$
\pi(\theta\mid y)=\frac{\pi(\theta,y)}{\pi(y)},
\qquad
\pi(y\mid\theta)=\frac{\pi(\theta,y)}{\pi(\theta)}.
$$

So joint density is

$$
\pi(\theta,y)=\pi(y\mid\theta)\pi(\theta).
$$

Substitute into first definition:

$$
\pi(\theta\mid y)=\frac{\pi(y\mid\theta)\pi(\theta)}{\pi(y)},
$$

where

$$
\pi(y)=\int \pi(y\mid\theta)\pi(\theta)\,d\theta
$$

(or sum in discrete case).

#### Why denominator matters
It normalizes posterior so total probability is 1.

#### Kernel form used in derivations

$$
\pi(\theta\mid y)\propto \pi(y\mid\theta)\pi(\theta).
$$

Use kernel to identify distribution family, then normalize if needed.

---

### 2.2 Exchangeability and de Finetti motivation

Exchangeability means:

$$
\pi(y_1,\ldots,y_n)=\pi(y_{\sigma(1)},\ldots,y_{\sigma(n)})
$$

for any permutation $\sigma$.

Interpretation:
- order of observations does not matter,
- symmetry is weaker than independence.

Why this matters:
De Finetti intuition says exchangeable observations can be represented as conditionally i.i.d. given latent parameter(s), giving a coherent basis for Bayesian parameter models.

---

### 2.3 Conjugate Bayesian inference

#### 2.3.1 Binomial-Beta

Model:

$$
Y\mid p \sim \text{Bin}(n,p),
\quad
p\sim\text{Beta}(\alpha,\beta).
$$

Likelihood kernel:

$$
\pi(y\mid p)\propto p^y(1-p)^{n-y}.
$$

Prior kernel:

$$
\pi(p)\propto p^{\alpha-1}(1-p)^{\beta-1}.
$$

Multiply:

$$
\pi(p\mid y)\propto p^{y+\alpha-1}(1-p)^{n-y+\beta-1}.
$$

Recognize Beta kernel:

$$
p\mid y\sim\text{Beta}(\alpha+y,\beta+n-y).
$$

#### 2.3.2 Exponential-Gamma

If $Y_i\mid\lambda\sim\text{Exp}(\lambda)$ i.i.d. and $\lambda\sim\Gamma(\alpha,\beta)$,

$$
\pi(\lambda\mid y)\propto \lambda^{n+\alpha-1}\exp\left[-\lambda\left(\beta+\sum y_i\right)\right],
$$

hence

$$
\lambda\mid y\sim\Gamma\left(\alpha+n,\beta+\sum y_i\right).
$$

#### 2.3.3 Normal likelihood + Normal prior (known variance)

Model:

$$
Y_i\mid\mu\sim N(\mu,\sigma^2),
\quad
\mu\sim N(\mu_0,\tau_0^2).
$$

Posterior is normal with precision additivity:

$$
\tau_n^{-2}=\tau_0^{-2}+n\sigma^{-2},
$$

$$
\mu_n=\tau_n^2\left(\frac{\mu_0}{\tau_0^2}+\frac{n\bar y}{\sigma^2}\right).
$$

Interpretation:
posterior mean is precision-weighted blend of prior mean and sample mean.

---

### 2.4 Posterior summaries and credible intervals

Given posterior $\pi(\theta\mid y)$:
- posterior mean $E[\theta\mid y]$,
- posterior median,
- MAP $\arg\max\pi(\theta\mid y)$,
- credible interval $[a,b]$ satisfying

$$
P(a\le\theta\le b\mid y)=1-\alpha.
$$

Exam-critical distinction:
- CI (frequentist): random interval, fixed parameter.
- Credible interval (Bayesian): fixed interval after data, probability statement on parameter.

---

### 2.5 Posterior predictive distribution

For future observation $\tilde y$:

$$
\pi(\tilde y\mid y)=\int \pi(\tilde y\mid\theta)\pi(\theta\mid y)\,d\theta.
$$

Why superior to plug-in prediction:
- integrates parameter uncertainty,
- avoids overconfident forecasts.

---

### 2.6 Non-informative priors and Jeffreys prior

Uniform priors are not invariant under reparameterization.

Jeffreys prior:

$$
\pi_J(\theta)\propto \sqrt{I(\theta)},
$$

where $I(\theta)$ is Fisher information.

Why useful:
- objective/reference flavor,
- transformation invariance under smooth one-to-one maps.

---

### 2.7 Bernstein-von Mises theorem (high-level)

Under regularity and large sample size,

$$
\pi(\theta\mid y) \approx N\left(\hat\theta_{MLE},\ [nI(\theta_0)]^{-1}\right).
$$

Interpretation:
- Bayesian posterior and frequentist asymptotics often align in regular large-sample regimes.

---

### 2.8 Sampling methods

#### Inverse transform
If $U\sim U(0,1)$ and $X=F^{-1}(U)$, then $X$ has CDF $F$.

#### Rejection sampling
Need proposal $g$ and $M$ such that target $\pi(x)\le Mg(x)$.
Algorithm:
1. sample $X\sim g$, $U\sim U(0,1)$,
2. accept if

$$
U\le \frac{\pi(X)}{Mg(X)}.
$$

Acceptance efficiency depends on envelope tightness.

#### Ziggurat idea
Piecewise envelope design for fast generation from common distributions.

---

### 2.9 MCMC theory to practice

#### Markov chain essentials
Stationary distribution $\pi$ satisfies

$$
\pi(A)=\int \pi(d\theta)P(\theta,A).
$$

With ergodicity, sample averages converge to posterior expectations.

#### Metropolis-Hastings
Proposal $q(\theta'\mid\theta)$ and acceptance:

$$
\alpha(\theta,\theta')=
\min\left(1,
\frac{\pi(\theta'\mid y)q(\theta\mid\theta')}{\pi(\theta\mid y)q(\theta'\mid\theta)}
\right).
$$

#### Gibbs sampling
Sample each block from full conditional exactly; acceptance probability is 1.

#### Metropolis-within-Gibbs
Use MH step for blocks with intractable full conditionals, Gibbs for others.

#### Diagnostics
- trace plot stability,
- autocorrelation decay,
- ESS,
- burn-in and tuning.

---

### 2.10 Advanced computation topics from module

#### Gaussian processes

$$
f\sim GP(m,k)
$$

means any finite vector $(f(x_1),\ldots,f(x_n))$ is multivariate normal with covariance matrix from kernel $k$.

#### Data augmentation
Introduce latent variables to simplify conditional sampling.

#### ABC
Likelihood-free approach:
- sample parameter from prior,
- simulate pseudo-data,
- accept if simulated summaries close to observed.

Trade-off: smaller tolerance means better approximation but lower acceptance.

---

## 3) Worked Examples (basic -> exam level)

### Example 1 (basic): bot-rate inference (Binomial-Beta)

Data: $n=200$, $y=3$, prior $p\sim \text{Beta}(1,1)$.

Posterior:

$$
p\mid y\sim\text{Beta}(4,198).
$$

Posterior mean:

$$
E[p\mid y]=\frac{4}{202}\approx 0.0198.
$$

MAP:

$$
\frac{4-1}{4+198-2}=\frac{3}{200}=0.015.
$$

Reasoning: mean and MAP differ because posterior is skewed near zero.

---

### Example 2 (intermediate): Exponential-Gamma posterior and prediction

Suppose sum of waiting times is $S$ from $n$ observations.
Posterior:

$$
\lambda\mid y\sim\Gamma(\alpha+n,\beta+S).
$$

Posterior predictive:

$$
\pi(\tilde y\mid y)=\int \lambda e^{-\lambda\tilde y}\,\pi(\lambda\mid y)d\lambda.
$$

Step reasoning:
1. write exponential likelihood for future point,
2. average with gamma posterior,
3. integrate analytically using gamma integral identity.

---

### Example 3 (intermediate): inverse transform from worksheet style

If CDF is $F(y)=(y/4)^4$ on $[0,4]$, then

$$
U=F(Y)=\left(\frac{Y}{4}\right)^4
\Rightarrow Y=4U^{1/4}.
$$

Hence algorithm:
1. sample $U\sim U(0,1)$,
2. output $Y=4U^{1/4}$.

---

### Example 4 (intermediate): MH random walk for geometric posterior

Posterior kernel for $p\in(0,1)$:

$$
\pi(p\mid y)\propto p^{N+\alpha-1}(1-p)^{\sum y_i-N+\beta-1}.
$$

Proposal $p'\sim U[p-\epsilon,p+\epsilon]$ (with boundary handling).
Acceptance ratio:

$$
\alpha=\min\left(1,\frac{\pi(p'\mid y)}{\pi(p\mid y)}\right)
$$

(for symmetric proposal in interior).

---

### Example 5 (advanced): Assignment 3 comparative-judgement model

Model:

$$
\text{logit}(\pi_{ij})=\lambda_i-\lambda_j,
\quad
Y_{ij}\sim\text{Bin}(n_{ij},\pi_{ij}),
\quad
\lambda_1=0,
\quad
\lambda_k\sim N(0,\sigma^2),\ k=2,\ldots,28.
$$

Posterior kernel:

$$
\pi(\lambda\mid y)
\propto
\prod_{i<j}\pi_{ij}^{y_{ij}}(1-\pi_{ij})^{n_{ij}-y_{ij}}
\times
\prod_{k=2}^{28}\exp\left(-\frac{\lambda_k^2}{2\sigma^2}\right).
$$

Because closed form is unavailable, use component-wise MH or block MH.

---

## 4) Guided Practice (from Drive content)

### 4.1 Foundations and conjugacy (problem sheets week1/week2/week4&5)

#### GP-B1: derive likelihood + MLE + posterior for geometric model

Expected full solution template:
1. write product likelihood,
2. take log and solve score equation,
3. multiply with Beta prior,
4. identify posterior Beta parameters,
5. compare MLE and posterior mean.

Common mistakes:
- forgetting parameter support,
- mixing shape/rate notation.

Examiner expectation:
- clean algebra and final identified distribution family.

#### GP-B2: true/false conceptual statements
(from week2 conceptual items)

Approach:
- check each statement against formal definition,
- give one-line justification or counterexample.

---

### 4.2 Sampling methods (week3/week4)

#### GP-B3: inverse transform construction
- derive CDF,
- invert CDF carefully with domain check,
- specify algorithm steps.

#### GP-B4: rejection sampling for half-normal
- choose proposal family,
- derive valid $M$ bound,
- compute acceptance probability expression.

Common mistakes:
- invalid envelope ($M$ too small),
- not proving support inclusion.

---

### 4.3 MCMC block (week7/week8/week9/week10)

#### GP-B5: construct MH algorithm with acceptance ratio
Checklist:
1. target posterior kernel,
2. proposal distribution,
3. acceptance formula,
4. initialization, burn-in, retained draws,
5. diagnostics.

#### GP-B6: Gibbs and MwG design
- derive full conditionals where closed form exists,
- use MH for remaining blocks,
- explain why Gibbs acceptance is always 1.

#### GP-B7: observed vs complete likelihood (augmentation)
- identify latent component,
- derive full conditional distributions,
- write full Gibbs cycle.

---

### 4.4 Advanced computation and GP (week11)

#### GP-B8: covariance function closure properties
- prove product of covariance kernels is covariance kernel (PSD argument).

#### GP-B9: GP posterior and conditional sampling
- write joint Gaussian,
- condition analytically,
- derive posterior mean/covariance formulas.

---

### 4.5 Assignment-focused guided practice

#### Assignment 1 (bootstrap)
- paired resampling logic,
- implement statistic function,
- replicate 5000 times,
- summarize histogram/mean/variance,
- discuss when bootstrap may fail.

#### Assignment 2 (sampling + Monte Carlo)
- volume estimation by simulation,
- error-rate behavior with sample size,
- custom sampler construction for target density.

#### Assignment 3 (MCMC comparative judgement)
- posterior derivation,
- acceptance probability,
- chain diagnostics and interpretation of ranked posteriors.

---

## 5) Advanced Insights

### 5.1 Intuition hacks
1. Prior is regularization with interpretation.
2. Posterior is not a single number: it is an uncertainty geometry.
3. Predictive distribution is where decision value lives.
4. MCMC is optimization-free integration by simulation.

### 5.2 Cross-topic connections
- Conjugacy teaches pattern recognition used in full-conditionals.
- Rejection/inverse-transform intuition transfers to MH acceptance logic.
- Bernstein-von Mises links Bayesian posteriors to frequentist asymptotics.

### 5.3 Practical shortcuts
- Work with log-kernels to avoid numerical underflow.
- For MH random walk, tune proposal scale to avoid over-sticky or over-rejecting chains.
- Diagnose first, interpret second.

---

## 6) Exam Strategy Section

### 6.1 Most important topics
1. Bayes theorem and posterior derivation mechanics
2. Conjugate updates (Beta-Binomial, Gamma-Exponential/Poisson, Normal-Normal)
3. Credible intervals and posterior summaries
4. Sampling algorithms and MCMC design
5. Jeffreys prior and invariance concepts
6. Posterior predictive and GP basics

### 6.2 Question patterns
- derive posterior up to proportionality,
- identify distribution and support,
- construct MH/Gibbs sampler,
- compare interpretation of Bayesian vs frequentist quantities,
- discuss prior sensitivity.

### 6.3 Time management strategy
- 15%: quick scan and ranking,
- 50%: high-confidence derivation problems,
- 25%: MCMC/design and conceptual reasoning,
- 10%: final notation/support/interpretation checks.

### 6.4 Common mistakes
- dropping normalizing support constraints,
- confusing shape/rate parameters,
- writing MCMC algorithm without acceptance formula,
- interpreting credible intervals as frequentist CIs.

---

## 7) Summary Sheets

### 7.1 Formula sheet

#### Bayes rule
$$
\pi(\theta\mid y)=\frac{\pi(y\mid\theta)\pi(\theta)}{\int\pi(y\mid\theta)\pi(\theta)d\theta}.
$$

#### Conjugate updates
- Binomial-Beta:
$$
\text{Beta}(\alpha,\beta) \to \text{Beta}(\alpha+y,\beta+n-y).
$$

- Exponential/Gamma:
$$
\Gamma(\alpha,\beta) \to \Gamma(\alpha+n,\beta+\sum y_i).
$$

- Normal-Normal (known variance):
$$
\tau_n^{-2}=\tau_0^{-2}+n\sigma^{-2},
\quad
\mu_n=\tau_n^2\left(\mu_0/\tau_0^2+n\bar y/\sigma^2\right).
$$

#### Posterior predictive
$$
\pi(\tilde y\mid y)=\int\pi(\tilde y\mid\theta)\pi(\theta\mid y)d\theta.
$$

#### MH acceptance
$$
\alpha=\min\left(1,\frac{\pi(\theta'\mid y)q(\theta\mid\theta')}{\pi(\theta\mid y)q(\theta'\mid\theta)}\right).
$$

#### Jeffreys prior
$$
\pi_J(\theta)\propto\sqrt{I(\theta)}.
$$

### 7.2 Key concepts sheet
- Prior-likelihood-posterior chain
- Support-aware derivations
- Prediction as posterior integration
- MCMC as approximate posterior computation
- Diagnostics as mandatory validity step

### 7.3 Last-day revision sheet
1. Derive each conjugate posterior from memory.
2. Write MH and Gibbs pseudocode from memory.
3. Explain CI vs credible interval in one minute.
4. Recompute one full assignment-style posterior kernel.
5. Check all formula parameterizations (shape/rate).

---

## Final note
This document is designed for first-time mastery and final-exam performance. If you practice derivations and timed question solving from this structure, you will build both conceptual depth and exam speed.

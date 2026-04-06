# Foundations of Statistical Inference - Master Learning System (Gold Medal Track)

> Source basis: all files in `Foundation of Statistical Inference/`:
> lecture notes, summary sheet, weekly exercises, and weekly solutions.
> This document is fully from-scratch and exam-oriented.

---

## Complete Source Coverage Ledger (No topic skipped)

### Lecture-note chapter coverage
1. Probability spaces and measure basics
2. Random variables, distributions, integration, moments, MGFs
3. Multivariate distributions and MVN
4. Asymptotic theory (convergence, LLN, CLT)
5. Fundamental inference concepts
6. MLE and properties (invariance, asymptotic normality, delta method)
7. Hypothesis testing (NP, LRT, GLRT, t-tests)

### Weekly material coverage
- week1 to week11 exercise/solution streams in repository
- summary sheet week1-5
- Fisher information and asymptotic CI exercises
- GLRT and NP exercises

---

## 1) Foundation Building (from zero level)

### 1.1 Why statistical inference exists

Data are finite, noisy, and random.
Inference answers:
- what unknown quantity generated this data?
- how uncertain is our estimate?
- what decision can we justify mathematically?

### 1.2 Intuition-first perspective

Think of inference as reverse engineering:
- forward model: parameter $\theta$ -> data distribution,
- inverse problem: observed data -> plausible values of $\theta$.

### 1.3 Real-world relevance in finance/data science

- parameter estimation for return/risk models,
- confidence bounds for strategy performance,
- hypothesis tests for alpha significance,
- model comparison under uncertainty.

### 1.4 First-time learner roadmap

1. Probability language
2. Random variables and expectation
3. Convergence and asymptotics
4. Estimation
5. Testing

This order is essential: later theory depends on earlier definitions.

---

## 2) Core Theory (layered explanation)

### 2.1 Probability spaces and sigma-algebras

A probability space is $(\Omega,\mathcal{F},\mathbb{P})$:
- $\Omega$: sample space,
- $\mathcal{F}$: sigma-algebra of measurable events,
- $\mathbb{P}$: probability measure with $\mathbb{P}(\Omega)=1$.

Sigma-algebra properties:
1. $\Omega\in\mathcal{F}$,
2. $A\in\mathcal{F}\Rightarrow A^c\in\mathcal{F}$,
3. if $A_n\in\mathcal{F}$ then $\cup_n A_n\in\mathcal{F}$.

These guarantee event operations remain measurable.

---

### 2.2 Probability identities and conditional probability

Core identities:

$$
\mathbb{P}(A^c)=1-\mathbb{P}(A),
$$

$$
\mathbb{P}(A\cup B)=\mathbb{P}(A)+\mathbb{P}(B)-\mathbb{P}(A\cap B).
$$

Conditional probability:

$$
\mathbb{P}(A\mid B)=\frac{\mathbb{P}(A\cap B)}{\mathbb{P}(B)}.
$$

Independence:

$$
\mathbb{P}(A\cap B)=\mathbb{P}(A)\mathbb{P}(B).
$$

---

### 2.3 Random variables and distributions

Random variable $X:\Omega\to\mathbb{R}$ is measurable.
Distribution of $X$:

$$
\mathbb{P}_X(B)=\mathbb{P}(X\in B),\quad B\in\mathcal{B}(\mathbb{R}).
$$

Expectation of transform (LOTUS):

Discrete:

$$
\mathbb{E}[g(X)] = \sum_x g(x)p_X(x),
$$

Continuous:

$$
\mathbb{E}[g(X)] = \int g(x)f_X(x)dx.
$$

---

### 2.4 Integration, moments, and MGFs

Moment generating function:

$$
M_X(t)=\mathbb{E}[e^{tX}].
$$

Moments from derivatives:

$$
M'_X(0)=\mathbb{E}[X],
\quad
M''_X(0)=\mathbb{E}[X^2].
$$

Why this matters:
- MGFs identify distributions,
- MGFs simplify sum/distribution arguments,
- MGFs support asymptotic derivations.

---

### 2.5 Multivariate distributions

For vector $X=(X_1,\ldots,X_d)^\top$:

$$
\mu=\mathbb{E}[X],
\quad
\Sigma=\mathrm{Cov}(X)=\mathbb{E}[(X-\mu)(X-\mu)^\top].
$$

MVN closure:
if $X\sim N_d(\mu,\Sigma)$ then $AX+b\sim N(A\mu+b,A\Sigma A^\top)$.

Important exam fact:
for MVN, zero covariance implies independence of components.

---

### 2.6 Asymptotic theory

#### Convergence in probability

$$
X_n\xrightarrow{P}X
\iff
\forall\epsilon>0,\ \mathbb{P}(|X_n-X|>\epsilon)\to 0.
$$

#### Convergence in distribution

$$
X_n\xrightarrow{d}X
\iff
F_{X_n}(x)\to F_X(x)
$$

at continuity points of $F_X$.

#### LLN
For i.i.d. with finite mean $\mu$:

$$
\bar X_n\xrightarrow{P}\mu.
$$

#### CLT
For i.i.d. with mean $\mu$, variance $\sigma^2$:

$$
\sqrt{n}\frac{\bar X_n-\mu}{\sigma}\xrightarrow{d}N(0,1).
$$

These are the foundation for asymptotic CIs and tests.

---

### 2.7 Point estimation and confidence intervals

Estimator $\hat\theta_n=T(X_1,\ldots,X_n)$.
Key criteria:
- bias,
- variance,
- MSE,
- consistency,
- asymptotic normality.

Confidence interval (level $1-\alpha$): random interval $[L,U]$ with

$$
\mathbb{P}_\theta(L\le\theta\le U)\ge 1-\alpha.
$$

Asymptotic normal CI template:

$$
\hat\theta_n \pm z_{1-\alpha/2}\,\widehat{SE}(\hat\theta_n).
$$

---

### 2.8 Maximum Likelihood Estimation (MLE)

Likelihood:

$$
L(\theta;x)=\prod_{i=1}^n f(x_i;\theta),
\quad
\ell(\theta)=\log L(\theta;x).
$$

MLE:

$$
\hat\theta_{MLE}=\arg\max_{\theta\in\Theta}L(\theta;x).
$$

#### Invariance property
If $\eta=g(\theta)$ then

$$
\hat\eta_{MLE}=g(\hat\theta_{MLE}).
$$

#### Asymptotic normality
Under regularity:

$$
\sqrt{n}(\hat\theta_{MLE}-\theta_0)\xrightarrow{d}N(0,I(\theta_0)^{-1}).
$$

Fisher information:

$$
I(\theta)=\mathbb{E}\left[\left(\frac{\partial}{\partial\theta}\log f(X;\theta)\right)^2\right]
=-\mathbb{E}\left[\frac{\partial^2}{\partial\theta^2}\log f(X;\theta)\right].
$$

---

### 2.9 Delta method

If

$$
\sqrt{n}(\hat\theta_n-\theta)\xrightarrow{d}N(0,\sigma^2),
$$

then for differentiable $g$:

$$
\sqrt{n}(g(\hat\theta_n)-g(\theta))\xrightarrow{d}N\left(0,[g'(\theta)]^2\sigma^2\right).
$$

Used to derive CIs for transformed parameters (frequent week10 style task).

---

### 2.10 Hypothesis testing

#### Framework
Test $H_0$ vs $H_1$ with rejection region $\mathcal{R}$.
Type-I error (size) and power define quality.

#### Neyman-Pearson (simple vs simple)
Most powerful level-$\alpha$ tests are likelihood-ratio threshold tests.

#### LRT / GLRT
Statistic:

$$
\Lambda(x)=\frac{\sup_{\theta\in\Theta_0}L(\theta;x)}{\sup_{\theta\in\Theta}L(\theta;x)}.
$$

Large-sample calibration often uses

$$
-2\log\Lambda \approx \chi^2_{df}.
$$

---

## 3) Worked Examples

### Example 1 (basic): Bernoulli MLE

Data $X_i\sim\text{Bern}(p)$, $S=\sum X_i$.

Likelihood:

$$
L(p)=p^S(1-p)^{n-S}.
$$

Log-likelihood:

$$
\ell(p)=S\log p+(n-S)\log(1-p).
$$

Derivative:

$$
\ell'(p)=\frac{S}{p}-\frac{n-S}{1-p}=0
$$

so

$$
\hat p = \frac{S}{n}=\bar X.
$$

Second derivative negative -> maximum.

---

### Example 2 (intermediate): asymptotic CI for Bernoulli p

Using CLT and plug-in variance:

$$
\hat p \pm z_{1-\alpha/2}\sqrt{\frac{\hat p(1-\hat p)}{n}}.
$$

Reasoning:
- asymptotic normality of sample proportion,
- estimated standard error from $\hat p$.

---

### Example 3 (intermediate): Exponential MLE and transformed CI

If $X_i\sim\text{Exp}(\theta)$ (rate form), MLE:

$$
\hat\theta = \frac{1}{\bar X}.
$$

Then use asymptotic normality and delta method to build CI for $\theta$ and for $1/\theta$.

---

### Example 4 (intermediate): Fisher information in Bernoulli model

For one observation:

$$
\ell(p)=x\log p + (1-x)\log(1-p),
$$

$$
\ell''(p)=-\frac{x}{p^2}-\frac{1-x}{(1-p)^2}.
$$

Take expectation:

$$
I_1(p)=\frac{1}{p(1-p)},
\quad
I_n(p)=\frac{n}{p(1-p)}.
$$

---

### Example 5 (advanced): GLRT template derivation

1. compute unrestricted MLE $\hat\theta$,
2. compute restricted MLE $\tilde\theta\in\Theta_0$,
3. form

$$
\Lambda=\frac{L(\tilde\theta)}{L(\hat\theta)},
$$

4. use $-2\log\Lambda$ and asymptotic calibration.

---

## 4) Guided Practice (from Drive sheets)

### 4.1 Week1-Week3 foundation set

#### GP-S1: prove sigma-algebra closure properties
Include complements, finite unions/intersections, set differences.

#### GP-S2: prove weighted sum of probability measures criterion
Show necessity and sufficiency of coefficient sum = 1.

#### GP-S3: independence under complements
If A and B independent, prove A^c and B^c independent.

#### GP-S4: Bayes theorem puzzle (Monty Hall type)
Form posterior probabilities and compare stay/switch decisions.

Common mistakes:
- informal reasoning without conditional-probability equations.

Examiner expectation:
- explicit event definitions and Bayes steps.

---

### 4.2 Week8-Week10 MLE + asymptotic CI block

#### GP-S5: derive likelihood and MLE for Bernoulli model
#### GP-S6: construct asymptotic CI with CLT
#### GP-S7: compute Fisher information for exponential model
#### GP-S8: build transformed-parameter CI via delta method

Common mistakes:
- wrong variance scaling with n,
- plugging true parameter instead of estimator in SE.

---

### 4.3 Week11 hypothesis-testing block

#### GP-S9: NP lemma construction
Build most powerful test and threshold criterion.

#### GP-S10: derive GLRT statistic
Write restricted and unrestricted maxima clearly and simplify.

#### GP-S11: asymptotic level calibration
Use limit distribution to obtain rejection threshold.

Common mistakes:
- incorrect degrees of freedom,
- confusion between p-value and test size.

---

### 4.4 Multivariate and MGF exercises

#### GP-S12: sum of independent normals is normal
Use MGF multiplication or characteristic function route.

#### GP-S13: covariance calculations and interpretation
State when covariance zero implies independence and when not.

---

## 5) Advanced Insights

### 5.1 Intuition hacks
1. LLN gives consistency intuition, CLT gives uncertainty shape.
2. MLE is curvature-seeking: information = local curvature magnitude.
3. Delta method is chain rule for asymptotic distributions.
4. LRT compares constrained vs unconstrained best fit.

### 5.2 Cross-topic connections
- Asymptotics power both CI construction and hypothesis testing.
- Fisher information appears in MLE variance and objective priors (Bayesian link).
- GLRT behavior depends on same regularity assumptions behind MLE asymptotics.

### 5.3 Practical shortcuts
- Always work on log-likelihood, not likelihood.
- Write parameter support before differentiation.
- Check second derivative or boundary behavior for maxima.

---

## 6) Exam Strategy Section

### 6.1 Most important topics
1. MLE derivation and properties
2. LLN/CLT and convergence definitions
3. Asymptotic CI and delta method
4. Fisher information calculations
5. NP, LRT, GLRT derivations
6. MVN transformations and independence logic

### 6.2 Question patterns
- derive estimator,
- show asymptotic distribution,
- construct CI/test,
- justify assumptions,
- interpret output.

### 6.3 Time management strategy
- 10% scan,
- 55% derivation-heavy high-confidence,
- 25% medium confidence,
- 10% final check for notation and conditions.

### 6.4 Common mistakes
- mixing convergence in probability vs distribution,
- missing regularity assumptions,
- algebra slips in score equations,
- using incorrect test statistic distribution.

---

## 7) Summary Sheets

### 7.1 Formula sheet

#### LLN and CLT
$$
\bar X_n\xrightarrow{P}\mu,
\qquad
\sqrt{n}\frac{\bar X_n-\mu}{\sigma}\xrightarrow{d}N(0,1).
$$

#### MLE asymptotics
$$
\sqrt{n}(\hat\theta_{MLE}-\theta_0)\xrightarrow{d}N(0,I(\theta_0)^{-1}).
$$

#### Fisher information
$$
I(\theta)=\mathbb{E}\left[(\partial_\theta\log f(X;\theta))^2\right].
$$

#### Delta method
$$
\sqrt{n}(g(\hat\theta)-g(\theta))\xrightarrow{d}N\left(0,[g'(\theta)]^2\sigma^2\right).
$$

#### LRT
$$
\Lambda=\frac{\sup_{\Theta_0}L}{\sup_{\Theta}L},
\quad
-2\log\Lambda\approx\chi^2_{df}.
$$

### 7.2 Key concepts sheet
- probability space and measurability,
- model -> estimator -> uncertainty -> decision,
- asymptotics as finite-sample approximation tool,
- testing as controlled error decision framework.

### 7.3 Last-day revision sheet
1. Re-derive 3 core MLEs from memory.
2. Re-derive one asymptotic CI and one delta-method CI.
3. Derive one GLRT statistic from scratch.
4. Recite convergence definitions precisely.

---

## Final note
This document is designed to be self-sufficient for first-time learning and strong enough for top-rank exam performance when practiced with timed derivations.

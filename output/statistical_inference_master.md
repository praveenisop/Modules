# Foundations of Statistical Inference - Master Learning System

> Module sources: all files in `Foundation of Statistical Inference/`, including lecture notes (`Lecture notes - 7 Dec (1).pdf`), summary sheets, and weekly exercise/solution sets.

---

## Extracted Syllabus (From Repository)

1. Probability basics
   - probability spaces, sigma-algebras, measures
   - conditional probability, independence
2. Random variables
   - measurability, distributions
   - integration and expectation
   - moments and mgfs
   - standard univariate distributions
3. Multivariate distributions
   - random vectors, covariance
   - multivariate normal
   - distributional consequences of independence
4. Asymptotic theory
   - convergence concepts
   - LLN
   - convergence in distribution and CLT
5. Fundamental inference concepts
   - point estimation
   - confidence intervals
6. Maximum Likelihood Estimation
   - definition, examples
   - invariance
   - asymptotic normality
   - delta method
7. Hypothesis testing
   - framework, size/power
   - one-sample and two-sample t-tests
   - likelihood ratio tests and GLRT
8. Technical appendix (non-examinable)
   - Borel-Cantelli, strong LLN proof, advanced integration notes

Weekly exercise/solution themes include:
- MLE derivations,
- asymptotic CIs,
- Fisher information,
- delta method,
- Neyman-Pearson and LRT/GLRT constructions,
- multivariate normal manipulations,
- Monte Carlo exercise components.

---

# 1) FOUNDATION (FROM ZERO)

## 1.1 Why statistical inference exists
Data are finite and noisy. Decision-makers still need conclusions about unknown quantities (parameters, risks, effects).

Inference is the mathematical discipline that turns finite random samples into justified statements about unknowns.

## 1.2 Big picture workflow
1. Build probabilistic model \(\{f(x;\theta):\theta\in\Theta\}\).
2. Observe sample \(X_1,\dots,X_n\).
3. Estimate \(\theta\) and uncertainty.
4. Make decisions (CI/test/prediction) with controlled error behavior.

## 1.3 Finance applications
- Estimating volatility, tail index, default probabilities.
- Building confidence bands around expected returns/spreads.
- Testing alpha significance (signal vs noise).
- Model-selection and risk-control thresholds.

---

# 2) CORE THEORY

## 2.1 Probability-space fundamentals
A probability space is \((\Omega,\mathcal F,\mathbb P)\):
- \(\Omega\): outcomes,
- \(\mathcal F\): sigma-algebra of measurable events,
- \(\mathbb P\): probability measure with \(\mathbb P(\Omega)=1\).

Key set-probability identities:
\[
\mathbb P(A^c)=1-\mathbb P(A),
\]
\[
\mathbb P(A\cup B)=\mathbb P(A)+\mathbb P(B)-\mathbb P(A\cap B).
\]

Conditional probability:
\[
\mathbb P(A\mid B)=\frac{\mathbb P(A\cap B)}{\mathbb P(B)}\quad (\mathbb P(B)>0).
\]
Independence: \(\mathbb P(A\cap B)=\mathbb P(A)\mathbb P(B)\).

---

## 2.2 Random variables, distributions, expectation
Random variable \(X:\Omega\to\mathbb R\) measurable.
Distribution measure:
\[
\mathbb P_X(B)=\mathbb P(X\in B),\quad B\in\mathcal B(\mathbb R).
\]

Expectation (discrete/continuous):
\[
\mathbb E[g(X)] = \sum_x g(x)\,p_X(x)
\quad\text{or}\quad
\int g(x)f_X(x)dx.
\]

LotUS (law of unconscious statistician) unifies transformed expectations.

---

## 2.3 Moments and MGFs
Moment generating function:
\[
M_X(t)=\mathbb E[e^{tX}],
\]
when finite near 0.

Derivatives at 0 recover moments:
\[
M_X'(0)=\mathbb E[X],\quad M_X''(0)=\mathbb E[X^2].
\]

MGFs characterize distributions (under standard conditions).

---

## 2.4 Multivariate distributions
For random vector \(X=(X_1,\dots,X_d)^\top\):
\[
\mu=\mathbb E[X],
\quad
\Sigma=\mathrm{Cov}(X)=\mathbb E[(X-\mu)(X-\mu)^\top].
\]

Independence implies covariance 0, but converse generally false (except under specific families like multivariate normal).

Multivariate normal:
\[
X\sim N_d(\mu,\Sigma)
\]
has linear-transform closure: \(AX+b\sim N(A\mu+b,A\Sigma A^\top)\).

---

## 2.5 Convergence and asymptotics

### 2.5.1 Convergence in probability
\[
X_n\xrightarrow{P}X
\iff
\forall\epsilon>0:\ \mathbb P(|X_n-X|>\epsilon)\to0.
\]

### 2.5.2 Convergence in distribution
\[
X_n\xrightarrow{d}X
\iff
F_{X_n}(x)\to F_X(x)
\text{ at continuity points of }F_X.
\]

### 2.5.3 LLN
If \(X_i\) i.i.d. with finite mean \(\mu\),
\[
\bar X_n\xrightarrow{P}\mu
\]
(and strong version almost surely under stronger conditions).

### 2.5.4 CLT
If \(X_i\) i.i.d., mean \(\mu\), variance \(\sigma^2<\infty\), then
\[
\sqrt n\,\frac{\bar X_n-\mu}{\sigma}\xrightarrow{d}N(0,1).
\]

---

## 2.6 Point estimation and properties
Estimator: \(\hat\theta_n=T(X_1,\dots,X_n)\).

Core properties:
- Bias: \(\mathrm{Bias}(\hat\theta)=\mathbb E[\hat\theta]-\theta\),
- Variance,
- MSE: \(\mathrm{MSE}=\mathrm{Var}+\mathrm{Bias}^2\),
- Consistency: \(\hat\theta_n\to\theta\) in probability,
- Asymptotic normality.

---

## 2.7 Confidence intervals
A \((1-\alpha)\)-CI for \(\theta\) is random interval \([L(X),U(X)]\) such that
\[
\mathbb P_\theta(L\le \theta\le U)\ge1-\alpha.
\]

For asymptotic normal estimators:
\[
\hat\theta_n\pm z_{1-\alpha/2}\,\widehat{SE}(\hat\theta_n)
\]
provides asymptotic CI under regularity.

---

## 2.8 Maximum likelihood estimation (MLE)
Likelihood:
\[
L(\theta;x)=\prod_{i=1}^n f(x_i;\theta),
\quad
\ell(\theta)=\log L(\theta).
\]
MLE:
\[
\hat\theta_{MLE}=\arg\max_{\theta\in\Theta}L(\theta).
\]

### Invariance
For one-to-one \(g\),
\[
\widehat{g(\theta)}=g(\hat\theta_{MLE}).
\]

### Asymptotic normality
Under regularity:
\[
\sqrt n(\hat\theta_{MLE}-\theta_0)\xrightarrow{d}N\big(0,I(\theta_0)^{-1}\big),
\]
where Fisher information
\[
I(\theta)=\mathbb E\left[\left(\frac{\partial}{\partial\theta}\log f(X;\theta)\right)^2\right]
=-\mathbb E\left[\frac{\partial^2}{\partial\theta^2}\log f(X;\theta)\right].
\]

---

## 2.9 Delta method
If
\[
\sqrt n(\hat\theta_n-\theta)\xrightarrow{d}N(0,\sigma^2)
\]
and \(g\) differentiable at \(\theta\), then
\[
\sqrt n\big(g(\hat\theta_n)-g(\theta)\big)
\xrightarrow{d}N\big(0,[g'(\theta)]^2\sigma^2\big).
\]

Used heavily in weekly sheets for transformed-parameter CIs.

---

## 2.10 Hypothesis testing

### 2.10.1 Framework
Test \(H_0\) vs \(H_1\). Rejection region \(\mathcal R\).
- Size (type-I error): \(\alpha=\sup_{\theta\in\Theta_0}\mathbb P_\theta(X\in\mathcal R)\),
- Power: \(\beta(\theta)=\mathbb P_\theta(X\in\mathcal R),\ \theta\in\Theta_1\).

### 2.10.2 Neyman-Pearson (simple vs simple)
Most powerful level-\(\alpha\) test rejects for large likelihood ratio
\[
\frac{f(x;\theta_1)}{f(x;\theta_0)}.
\]

### 2.10.3 Likelihood ratio tests (LRT/GLRT)
Statistic
\[
\Lambda(x)=\frac{\sup_{\theta\in\Theta_0}L(\theta;x)}{\sup_{\theta\in\Theta}L(\theta;x)}.
\]
Equivalent \(-2\log\Lambda\) often asymptotically \(\chi^2\) with df difference (Wilks phenomenon).

---

# 3) WORKED EXAMPLES

## Example 1: MLE for Bernoulli parameter
\(X_i\sim \text{Bern}(p)\), \(\sum X_i = S\).
Likelihood:
\[
L(p)=p^S(1-p)^{n-S}.
\]
Log-likelihood:
\[
\ell(p)=S\log p+(n-S)\log(1-p).
\]
Set derivative to zero:
\[
\frac{S}{p}-\frac{n-S}{1-p}=0
\Rightarrow
\hat p=\frac Sn=\bar X.
\]
Second derivative negative, so maximum.

---

## Example 2: Asymptotic CI for Bernoulli \(p\)
By CLT and plug-in variance:
\[
\sqrt n\,\frac{\hat p-p}{\sqrt{p(1-p)}}\xrightarrow d N(0,1)
\Rightarrow
\hat p\pm z_{1-\alpha/2}\sqrt{\frac{\hat p(1-\hat p)}{n}}.
\]

---

## Example 3: Exponential rate MLE and transformed CI
If \(X_i\sim\text{Exp}(\theta)\) parameterized by rate \(\theta\), MLE:
\[
\hat\theta=1/\bar X.
\]
Using asymptotic normality and delta method for \(g(u)=1/u\), derive CI for \(\theta\), and similarly for \(1/\theta\).

---

## Example 4: Fisher information computation
For Bernoulli:
\[
\ell(p)=x\log p+(1-x)\log(1-p),
\quad
\frac{\partial^2\ell}{\partial p^2}=-\frac{x}{p^2}-\frac{1-x}{(1-p)^2}.
\]
Taking expectation:
\[
I_1(p)=\frac1{p(1-p)},
\quad
I_n(p)=\frac{n}{p(1-p)}.
\]

---

## Example 5: One-sample t test
Unknown variance normal model:
\[
T=\frac{\bar X-\mu_0}{S/\sqrt n}\sim t_{n-1}
\]
under \(H_0\). Reject two-sided at level \(\alpha\) if \(|T|>t_{n-1,1-\alpha/2}\).

---

## Example 6: GLRT template
Compute unrestricted MLE \(\hat\theta\) and restricted MLE \(\tilde\theta\in\Theta_0\).
Then
\[
\lambda=-2\big(\ell(\tilde\theta)-\ell(\hat\theta)\big).
\]
For large \(n\), compare to \(\chi^2_{df}\) cutoff.

---

# 4) GUIDED PRACTICE (FROM WEEKLY SHEETS)

## 4.1 Week 8/9-type MLE + asymptotic CI drills

### Q1
Write likelihood, derive MLE, verify max via second derivative.

### Q2
Construct asymptotic CI using Fisher information or CLT.

**Common mistakes**
- forgetting parameter support,
- not checking interior vs boundary maximizer,
- plugging true \(\theta\) instead of \(\hat\theta\) in SE.

---

## 4.2 Week 10 Fisher information + delta method

### Q3
Compute \(I(\theta)\), derive asymptotic distribution of MLE, build CI.

### Q4
Use delta method for transformed parameter (e.g., \(1/\theta\)).

**Examiner expectation**: explicit statement of theorem assumptions and each substitution step.

---

## 4.3 Week 11 NP/LRT/GLRT testing block

### Q5
Use Neyman-Pearson for simple-vs-simple test, derive critical region from likelihood ratio monotonicity.

### Q6
Derive GLRT statistic and asymptotic calibration.

**Common mistakes**
- mixing p-value and significance level definitions,
- wrong degrees of freedom in \(\chi^2\) approximation,
- not defining null parameter space clearly.

---

## 4.4 Multivariate normal and independence exercises

### Q7
Prove linear combination of independent normals is normal, derive mean/variance using MGF or characteristic function.

### Q8
Show covariance calculations and interpret when uncorrelated does/does not imply independence.

---

# 5) ADVANCED INSIGHTS

## 5.1 Conceptual shortcuts
- CI != posterior probability interval (unless Bayesian with specific posterior).
- MLE consistency is not enough; asymptotic distribution gives inferential precision.
- Fisher information is local curvature of log-likelihood.
- LRT compares best fit under constraint vs unconstrained fit.

## 5.2 Cross-topic bridges
- LLN justifies consistency; CLT justifies asymptotic normality.
- Delta method turns asymptotic normality into transformed-parameter inference.
- GLRT asymptotics leverage MLE theory and Taylor expansions.

## 5.3 Interview-level reasoning
Be able to explain:
- Why asymptotic normality can fail (boundary/non-regular models).
- Why some MLEs have nonstandard rates/distributions.
- When small-sample exact tests outperform asymptotics.

---

# 6) EXAM STRATEGY

## 6.1 Topic priority
1. MLE derivation + properties
2. CLT/LLN convergence reasoning
3. Asymptotic CI construction + delta method
4. Fisher information calculations
5. NP/LRT/GLRT framework and derivations
6. Multivariate normal identities

## 6.2 Typical question patterns
- "Derive estimator"
- "Show asymptotic distribution"
- "Construct CI/test at level \(\alpha\)"
- "Compare two methods/interpret assumptions"

## 6.3 Time-management template
- First: deterministic derivations (MLE, Fisher, CI).
- Second: longer proof-style testing questions.
- Last: conceptual interpretation and checks.

## 6.4 Common mistakes to avoid
- Missing regularity assumptions.
- Wrong variance scaling by \(n\).
- Confusing convergence types.
- Algebraic slips in log-likelihood derivatives.
- Incorrect rejection region direction in one-sided tests.

---

# 7) SUMMARY SHEETS

## 7.1 Formula sheet

### LLN/CLT
\[
\bar X_n\xrightarrow P\mu,
\qquad
\sqrt n\frac{\bar X_n-\mu}{\sigma}\xrightarrow d N(0,1).
\]

### MLE
\[
\hat\theta_{MLE}=\arg\max_\theta L(\theta),
\quad
\sqrt n(\hat\theta-\theta_0)\xrightarrow d N(0,I(\theta_0)^{-1}).
\]

### Fisher information
\[
I(\theta)=\mathbb E\left[\left(\partial_\theta\log f(X;\theta)\right)^2\right]
=-\mathbb E[\partial_{\theta\theta}^2\log f(X;\theta)].
\]

### Delta method
\[
\sqrt n(g(\hat\theta)-g(\theta))\xrightarrow d N\left(0,[g'(\theta)]^2\sigma^2\right).
\]

### LRT
\[
\Lambda=\frac{\sup_{\Theta_0}L}{\sup_{\Theta}L},
\qquad
-2\log\Lambda\approx\chi^2_{df}.
\]

## 7.2 Quick revision bullets
- Always define model, parameter space, and assumptions first.
- For asymptotics, show scaling and limiting distribution explicitly.
- For tests, write null/alternative and rejection region clearly.
- Track notation consistency (\(\theta\), \(\hat\theta\), \(\tilde\theta\)).

## 7.3 Last-day checklist
- Can you derive MLEs from scratch quickly?
- Can you produce an asymptotic CI with correct SE?
- Can you compute Fisher information for core families?
- Can you derive NP/LRT rejection rules without memorized shortcuts?

---

## Repository alignment note
This master file is synthesized from lecture-note structure plus weekly exercise/solution patterns in the repository and tuned for rigorous exam performance.

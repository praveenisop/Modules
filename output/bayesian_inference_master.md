# Bayesian Inference and Computation - Master Learning System (Full-Marks Deep Pass)

> Source basis (all in repository):
> - Core lecture notes (`4BIC_lecture_note_Billy (1).pdf`)
> - Lecture slides (`4bic_lecture_1_slides-*`, `4bic_slides-*`, `4bics-*`)
> - Problem sheets (`problems*.pdf`, `week4&5.pdf`, `problems6_week10.pdf`, `problems6_week11.pdf`)
> - Solutions (`solutions*.pdf`, `week7_solutions.pdf`)
> - Assignments (`Asignment.pdf`, `4bic__assignment_2 (1).pdf`, `assignment-3-3-1.pdf`)

This document is built for first-time learners targeting full marks.

---

## Complete Source Coverage Ledger (No topic skipped)

### Theory syllabus coverage
1. Fundamentals of Bayesian inference
2. Conditional probability, dependence, exchangeability
3. Bayes theorem derivation and interpretation
4. Conjugate inference (Binomial-Beta, Exponential-Gamma, Normal-Normal)
5. Posterior summaries, MAP, credible intervals
6. Posterior predictive distributions
7. Non-informative priors and Jeffreys prior
8. Bernstein-von Mises theorem (conceptual and asymptotic link)
9. Sampling methods (inverse transform, rejection, ziggurat)
10. MCMC (Markov chains, MH, Gibbs, MWG, diagnostics, tuning)
11. Advanced computation (GP, data augmentation, ABC)

### Practice and assessment coverage
- Problem sheets: chapter/week 1,2,3,4,5,6,7,8,9,10,11
- Solutions for corresponding sheets
- Assignment 1 bootstrap
- Assignment 2 Monte Carlo + sampling algorithm
- Assignment 3 comparative judgement MCMC model

---

## 1) Foundation Building (from zero level)

### 1.1 Why Bayesian inference exists
Classical inference treats parameters as fixed unknown constants. Bayesian inference treats uncertainty about parameters probabilistically.

Core question:
> Given prior knowledge and observed data, what is now plausible about the unknown parameter?

### 1.2 Intuition first
Bayesian updating is:
- prior belief (before data)
- data compatibility (likelihood)
- updated belief (posterior)

Analogy: medical diagnosis.
- prior = disease prevalence,
- likelihood = test performance,
- posterior = probability patient has disease after result.

### 1.3 Real-world relevance
- credit risk and default estimation,
- fraud/spam classification,
- adaptive strategy calibration,
- uncertainty-aware forecasting and portfolio decisions,
- latent-score models with MCMC in social/finance ranking problems.

### 1.4 First-time learning map
1. Understand Bayes theorem deeply.
2. Master conjugate algebra.
3. Learn predictive distribution.
4. Learn simulation tools.
5. Learn MCMC and diagnostics.
6. Integrate with advanced models.

---

## 2) Core Theory (layered explanation)

### 2.1 Bayes theorem derivation
Start with:

$$
\pi(\theta\mid y)=\frac{\pi(\theta,y)}{\pi(y)},
\qquad
\pi(y\mid\theta)=\frac{\pi(\theta,y)}{\pi(\theta)}.
$$

Therefore:

$$
\pi(\theta,y)=\pi(y\mid\theta)\pi(\theta)
$$

and

$$
\pi(\theta\mid y)=\frac{\pi(y\mid\theta)\pi(\theta)}{\pi(y)}
$$

with

$$
\pi(y)=\int \pi(y\mid\theta)\pi(\theta)\,d\theta.
$$

Kernel form used in nearly all derivations:

$$
\pi(\theta\mid y)\propto \pi(y\mid\theta)\pi(\theta).
$$

### 2.2 Exchangeability and de Finetti intuition
Exchangeability means invariant joint distribution under reordering:

$$
\pi(y_1,\ldots,y_n)=\pi(y_{\sigma(1)},\ldots,y_{\sigma(n)}).
$$

It is weaker than i.i.d. but often sufficient for coherent latent-parameter representations.

### 2.3 Conjugate inference

#### 2.3.1 Binomial-Beta
Model:

$$
Y\mid p\sim \text{Bin}(n,p),\quad p\sim \text{Beta}(\alpha,\beta).
$$

Likelihood kernel:

$$
\pi(y\mid p)\propto p^y(1-p)^{n-y}.
$$

Prior kernel:

$$
\pi(p)\propto p^{\alpha-1}(1-p)^{\beta-1}.
$$

Posterior kernel:

$$
\pi(p\mid y)\propto p^{y+\alpha-1}(1-p)^{n-y+\beta-1},
$$

hence

$$
p\mid y\sim \text{Beta}(\alpha+y,\beta+n-y).
$$

#### 2.3.2 Exponential-Gamma
If $Y_i\mid \lambda\sim \text{Exp}(\lambda)$ and $\lambda\sim \Gamma(\alpha,\beta)$:

$$
\pi(\lambda\mid y)\propto \lambda^{n+\alpha-1}\exp\left[-\lambda\left(\beta+\sum_i y_i\right)\right],
$$

so

$$
\lambda\mid y\sim \Gamma\left(\alpha+n,\beta+\sum_i y_i\right).
$$

#### 2.3.3 Normal-Normal (known variance)
For $Y_i\mid \mu\sim N(\mu,\sigma^2)$ and $\mu\sim N(\mu_0,\tau_0^2)$:

$$
\tau_n^{-2}=\tau_0^{-2}+n\sigma^{-2},
$$

$$
\mu_n=\tau_n^2\left(\frac{\mu_0}{\tau_0^2}+\frac{n\bar y}{\sigma^2}\right),
$$

and $\mu\mid y\sim N(\mu_n,\tau_n^2)$.

### 2.4 Posterior summaries and credible intervals
- posterior mean,
- posterior median,
- MAP,
- credible interval satisfying

$$
P(a\le\theta\le b\mid y)=1-\alpha.
$$

### 2.5 Posterior predictive distribution

$$
\pi(\tilde y\mid y)=\int \pi(\tilde y\mid\theta)\pi(\theta\mid y)\,d\theta.
$$

This integrates parameter uncertainty and is essential for realistic prediction.

### 2.6 Non-informative priors and Jeffreys prior

Jeffreys prior:

$$
\pi_J(\theta)\propto \sqrt{I(\theta)},
$$

with $I(\theta)$ Fisher information.

### 2.7 Bernstein-von Mises (high-level)
Under regularity and large $n$,

$$
\pi(\theta\mid y)\approx N\left(\hat\theta_{MLE},[nI(\theta_0)]^{-1}\right).
$$

### 2.8 Sampling methods

#### Inverse transform
If $U\sim U(0,1)$ and $X=F^{-1}(U)$ then $X\sim F$.

#### Rejection sampling
Need $\pi(x)\le M g(x)$.
Accept $X\sim g$ if

$$
U\le \frac{\pi(X)}{M g(X)}.
$$

#### Ziggurat
Piecewise-envelope acceleration for common distributions.

### 2.9 MCMC

#### MH acceptance

$$
\alpha(\theta,\theta')=
\min\left(1,
\frac{\pi(\theta'\mid y)q(\theta\mid\theta')}{\pi(\theta\mid y)q(\theta'\mid\theta)}
\right).
$$

#### Gibbs sampling
Sample exactly from full conditionals blockwise; acceptance is 1.

#### Diagnostics
Trace, autocorrelation, ESS, burn-in, proposal tuning.

### 2.10 Advanced computation
- GP prior over functions,
- data augmentation for latent variables,
- ABC when likelihood is intractable.

---

## 3) Worked Examples (basic -> exam level)

### Example 1: Binomial-Beta update
Data: $n=200$, $y=3$, prior $p\sim\text{Beta}(1,1)$.
Posterior:

$$
p\mid y\sim\text{Beta}(4,198).
$$

Posterior mean:

$$
E[p\mid y]=4/202\approx0.0198.
$$

### Example 2: Exponential-Gamma
If $n=10$, $\sum y_i=95$, prior $\Gamma(2,1)$:

$$
\lambda\mid y\sim\Gamma(12,96).
$$

### Example 3: inverse transform
If $F(y)=y^4/4^4$ for $0\le y\le 4$ then

$$
Y=4U^{1/4},\ U\sim U(0,1).
$$

### Example 4: MH for geometric posterior
Posterior kernel in $p$:

$$
\pi(p\mid y)\propto p^{N+\alpha-1}(1-p)^{\sum y_i-N+\beta-1}.
$$

Use symmetric random-walk proposal and MH ratio.

### Example 5: Assignment 3 model kernel

$$
\text{logit}(\pi_{ij})=\lambda_i-\lambda_j,
\quad
Y_{ij}\sim\text{Bin}(n_{ij},\pi_{ij}),
\quad
\lambda_1=0,
$$

$$
\pi(\lambda\mid y)\propto
\prod_{i<j}\pi_{ij}^{y_{ij}}(1-\pi_{ij})^{n_{ij}-y_{ij}}
\times
\prod_{k=2}^{28}\exp\left(-\lambda_k^2/(2\sigma^2)\right).
$$

---

## 4) Guided Practice (all repository sheets)

## 4.1 Chapter 1 sheet

### G1. Card conditional probabilities
(a) $P(Q\mid picture)=4/12=1/3$.
(b) $P(5\clubsuit\mid black)=1/26$.
(c) $P(black\mid not\ 5\clubsuit)=25/51$.

### G2. Frequentist event interpretability
- Bermuda triangle exists: not repeatable random trial -> no.
- roll a six: yes.
- infected person tests positive: yes.

### G3. Urn with two fair + one double-head coin
(a)
$$
P(H)=1\cdot(1/3)+(1/2)\cdot(2/3)=2/3.
$$
(b)
$$
P(double\mid H)=\frac{1\cdot(1/3)}{2/3}=1/2.
$$

### G4. Spam keyword Bayes
General formula:

$$
P(spam\mid bitcoin)=
\frac{P(bitcoin\mid spam)P(spam)}{P(bitcoin\mid spam)P(spam)+P(bitcoin\mid not)P(not)}.
$$

With equal priors and rates 0.8 vs 0.01:
$$
0.4/0.405\approx0.987654.
$$
With spam prior 0.8:
$$
0.64/0.642\approx0.996884.
$$

### G5. Headline interpretation
Scientist statement concerns $P(medication\mid cancer)$.
Headline implies $P(cancer\mid medication)$.
These differ unless Bayes adjustment with prevalence is included.

---

## 4.2 Week 2 sheet

### G6. Geometric likelihood, MLE, posterior
Likelihood:

$$
L(p)=\prod_{i=1}^N(1-p)^{y_i-1}p
=(1-p)^{\sum y_i-N}p^N.
$$

MLE:

$$
\hat p_{MLE}=N/\sum y_i.
$$

With $p\sim Beta(\alpha,\beta)$:

$$
p\mid y\sim Beta(N+\alpha,\sum y_i-N+\beta).
$$

Posterior mean:

$$
E[p\mid y]=(N+\alpha)/(\sum y_i+\alpha+\beta).
$$

Equality with MLE for all datasets requires improper boundary ($\alpha=\beta=0$) idea.

### G7. Gamma infectious period
If $T_i\sim Gamma(5,\theta)$, prior $\theta\sim Exp(0.01)$ and $n=100$, $\sum t_i=870$:

$$
\theta\mid t \sim Gamma(501,870.01).
$$

95% CrI in R:
`qgamma(c(0.025,0.975), shape=501, rate=870.01)`.

### G8. True/False block
(a) false,
(b) true,
(c) true,
(d) false.

### G9. Pareto with Gamma prior
If $f(y\mid\beta)=\beta y^{-\beta-1}$ for $y>1$ and $\beta\sim Gamma(a,b)$:

$$
\pi(\beta\mid y)\propto \beta^{N+a-1}\exp\left[-\beta\left(b+\sum_i \log y_i\right)\right],
$$

so

$$
\beta\mid y\sim Gamma\left(N+a,b+\sum_i\log y_i\right).
$$

---

## 4.3 Week 3 sheet

### G10. Density alpha y^3 1_[0,4]
(a) $\alpha=1/64$.
(b)
$$
F(y)=0 (y<0),\quad y^4/256 (0\le y\le 4),\quad 1 (y\ge 4).
$$
(c)
$$
Y=4U^{1/4}.
$$

### G11. Density (1/(2sqrt y)) exp(-sqrt y)
CDF:
$$
F(y)=1-e^{-\sqrt y},\ y>0.
$$
Sampler:
$$
Y=[-\log(1-U)]^2.
$$

### G12. Half-normal rejection sampler
With proposal $q_\lambda(x)=\lambda e^{-\lambda x}$:

$$
\frac{\pi(x)}{q(x)}=\frac{\sqrt{2/\pi}}{\lambda}
\exp\left(\lambda x-\frac{x^2}{2}\right)
$$

max at $x=\lambda$, giving

$$
M=\frac{\sqrt{2/\pi}}{\lambda}e^{\lambda^2/2}.
$$

Optimal $\lambda=1$, so $M=\sqrt{2e/\pi}$.

---

## 4.4 Week 4&5 sheet

### G13. Binomial-Beta sequential update
After N observations total successes S:

$$
p\mid y_{1:N} \sim Beta(\alpha+S,\beta+Nn-S).
$$

After observing $y_{N+1}$:

$$
p\mid y_{1:N+1} \sim Beta(\alpha+S+y_{N+1},\beta+Nn-S+n-y_{N+1}).
$$

Same as batch update with N+1 points (associativity of Bayes updates).

### G14. Poisson-Gamma posterior and predictive
Posterior:

$$
\lambda\mid y \sim Gamma\left(\alpha+\sum y_i,\beta+N\right).
$$

Predictive for new count is Negative Binomial after integrating out $\lambda$.

### G15. Change-of-variables theorem
For monotone smooth $Y=h(X)$:

$$
\pi_Y(y)=\pi_X(x(y))\left|\frac{dx}{dy}\right|.
$$

If $X\sim Exp(1)$, $Y=\sqrt X$, then

$$
\pi_Y(y)=2y e^{-y^2}1_{y\ge 0}.
$$

### G16. Invariant prior for exponential rate
Jeffreys prior:

$$
\pi(\lambda)\propto 1/\lambda.
$$

Posterior with n observations:

$$
\lambda\mid x \sim Gamma(n,\sum x_i).
$$

---

## 4.5 Week 7 sheet (Markov chains)

### G17. Alice chain
- interior: stay 1/2, move +1 with 1/4, move -1 with 1/4,
- 1 and 6 absorbing.
Not irreducible globally. Aperiodic states with self-loops.

### G18. Bob chain
jump +/-2 on circular state set with stay option.
Communicating classes split into odds and evens; not irreducible globally.
Aperiodicity from self-loop.

---

## 4.6 Week 8 and 9 sheets (MCMC)

### G19. MH for geometric posterior
Even with closed-form Beta posterior, implement MH random walk:
1. propose $p'$,
2. reject out-of-support,
3. accept with

$$
\alpha=\min\left(1,\frac{\pi(p'\mid y)}{\pi(p\mid y)}\right).
$$

### G20. Pareto MH
Target (as sheet states) proportional form, normal random-walk proposal for $\beta$.
Use MH ratio with proposal terms (cancel if symmetric support handling).

### G21. General Pareto with priors on alpha and beta
Posterior kernel from likelihood * priors; derive full conditionals and build Gibbs/MH hybrid.
Mixing checks:
- trace plots,
- ACF,
- ESS,
- multiple chains.

### G22. Gibbs as MH special case
When proposal is exact full conditional, MH acceptance simplifies to 1.

---

## 4.7 Week 10 sheet (censored/missing data)

### G23. Geometric with partial observation y8<9
Observed likelihood includes term $P(Y_8<9|p)=1-(1-p)^8$.
Complete-data Gibbs:
- sample p from Beta full conditional,
- sample y8 from truncated geometric over {1,...,8}.

### G24. Exponential with y5>6
Observed likelihood:

$$
L_{obs}(\lambda)=\lambda^4\exp\left[-\lambda\left(\sum_{i=1}^4 y_i+6\right)\right].
$$

With prior $Exp(\gamma)$:

$$
\lambda\mid obs \sim Gamma\left(5,\sum_{i=1}^4 y_i+6+\gamma\right).
$$

---

## 4.8 Week 11 sheet (GP and hierarchical)

### G25. Product of covariance functions
Schur product theorem on finite Gram matrices gives PSD closure.
Hence products of covariance functions remain covariance functions.

### G26. Linear kernel stationarity

$$
k_{lin}(x,x')=\sigma^2+\alpha^2(x-c)(x'-c)
$$
not stationary because depends on x and x' separately, not only x-x'.

### G27. GP with inverse-gamma hyperprior
Derive posterior and conditionals:
- $f^*\mid \alpha^2,y$: Gaussian by conditioning formulas,
- $\alpha^2\mid f^*,y$: inverse-gamma form from Gaussian quadratic term and IG prior.
Build two-block Gibbs sampler.

---

## 4.9 Assignment solutions

### G28. Assignment 1 bootstrap
Paired resampling of user pairs (Xi,Yi), not independent resampling of X and Y.
Compute bootstrap median of differences, repeat 5000 with fixed seed.

### G29. Assignment 2
- Monte Carlo estimate of 4D ball volume via hit/miss,
- error behavior roughly $O(M^{-1/2})$,
- sample from target $f(x)=4x e^{-2x^2}$ using inverse transform:

$$
X=\sqrt{-\frac12\log(1-U)}.
$$

### G30. Assignment 3
Derive posterior kernel for ward parameters and implement MH/MWG.
Report must include acceptance derivation, tuning, burn-in rationale, and uncertainty interpretation.

---

## 5) Advanced Insights

### 5.1 Intuition hacks
1. Posterior = compromise weighted by information strength.
2. Predictive distribution is where decisions happen.
3. MCMC quality is judged by mixing and ESS, not run length alone.

### 5.2 Cross-topic connections
- conjugacy helps build full conditionals,
- rejection/inverse-transform intuition clarifies MH,
- asymptotic links (BvM) connect Bayesian and frequentist views.

### 5.3 Practical shortcuts
- Use log-kernels,
- check support first,
- diagnose before interpreting posterior summaries.

---

## 6) Exam Strategy Section

### 6.1 Most important topics
1. Bayes theorem and posterior derivation mechanics
2. Conjugate updates and interpretation
3. Predictive distributions
4. MH/Gibbs construction and diagnostics
5. Non-informative priors and Jeffreys invariance
6. GP/advanced computation basics

### 6.2 Question patterns
- derive posterior up to proportionality,
- identify distribution family,
- construct MCMC algorithm,
- compare interpretations (Bayesian vs frequentist),
- discuss prior sensitivity.

### 6.3 Time management
- 15% scan,
- 50% derivation-heavy questions first,
- 25% MCMC/advanced questions,
- 10% final support/notation checks.

### 6.4 Common mistakes
- dropping support,
- mixing shape/rate,
- writing algorithm without acceptance probability,
- no diagnostics discussion.

---

## 7) Summary Sheets

### 7.1 Formula sheet

Bayes:

$$
\pi(\theta\mid y)=\frac{\pi(y\mid\theta)\pi(\theta)}{\int \pi(y\mid\theta)\pi(\theta)\,d\theta}.
$$

Conjugate templates:

$$
Beta(\alpha,\beta) \to Beta(\alpha+y,\beta+n-y),
$$

$$
Gamma(\alpha,\beta) \to Gamma(\alpha+n,\beta+\sum y_i).
$$

Predictive:

$$
\pi(\tilde y\mid y)=\int \pi(\tilde y\mid\theta)\pi(\theta\mid y)d\theta.
$$

MH acceptance:

$$
\alpha=\min\left(1,\frac{\pi(\theta'\mid y)q(\theta\mid\theta')}{\pi(\theta\mid y)q(\theta'\mid\theta)}\right).
$$

Jeffreys:

$$
\pi_J(\theta)\propto \sqrt{I(\theta)}.
$$

### 7.2 Key concepts sheet
- prior-likelihood-posterior chain,
- posterior uncertainty summaries,
- predictive integration,
- MCMC validity and diagnostics,
- parameterization awareness.

### 7.3 Last-day revision sheet
1. Derive 3 conjugate posteriors from memory.
2. Write MH and Gibbs pseudo-code from memory.
3. Explain CI vs credible interval precisely.
4. Solve one assignment-style kernel derivation in 15 minutes.

---

## Final note
This is a full-marks-oriented, self-contained Bayesian master note synthesized from all repository content.

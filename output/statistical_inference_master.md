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


---

## 8) Complete Solved Question Bank (all weekly sheets)

This section gives full-step solutions for all identifiable exercises in repository sheets.

### 8.1 Week 1 Exercises

#### S-Q1 (Exercise 1.1): sigma-algebra properties
Given sigma-algebra F:
(a) Empty set in F: since Omega in F and complements closed, empty=Omega^c in F.
(b) A,B in F => A union B in F: from closure under countable unions.
(c) A intersection B in F: use De Morgan,
$$
A\cap B = (A^c \cup B^c)^c.
$$
(d) Countable intersections in F:
$$
\cap_n A_n = (\cup_n A_n^c)^c.
$$
(e) Set difference in F:
$$
A\setminus B = A\cap B^c.
$$

#### S-Q2 (Exercise 1.2): weighted sum of probability measures
Let P= lambda1 P1 + lambda2 P2, lambda_i>=0.
Necessity: if P is probability measure, P(Omega)=1:
$$
1=P(Omega)=lambda1 P1(Omega)+lambda2 P2(Omega)=lambda1+lambda2.
$$
Sufficiency: if lambda1+lambda2=1, nonnegativity and countable additivity inherit by linearity; total mass 1 holds.

#### S-Q3 (Exercise 1.3): complements preserve independence
Given A,B independent:
$$
P(A^c\cap B^c)=1-P(A\cup B)=1-P(A)-P(B)+P(A)P(B)
=(1-P(A))(1-P(B))=P(A^c)P(B^c).
$$
So A^c and B^c independent.

#### S-Q4 (Exercise 1.4): Monty Hall via Bayes
Initially P(car behind A)=1/3, behind C (after host opens B with goat)=2/3 in aggregate.
Formal Bayes confirms switching to C gives probability 2/3 of winning.
Conclusion: switch.

---

### 8.2 Week 2 Exercises

#### S-Q5 (2.1): derivative of CDF equals density
For continuous density f:
$$
F_X(x)=\int_{-\infty}^x f(u)du
$$
By fundamental theorem of calculus, F'_X(x)=f(x).

#### S-Q6 (2.2): heads count in two fair flips
X in {0,1,2} with probabilities:
- P(0)=1/4,
- P(1)=1/2,
- P(2)=1/4.
CDF:
- 0 for x<0,
- 1/4 for 0<=x<1,
- 3/4 for 1<=x<2,
- 1 for x>=2.

#### S-Q7 (2.3): cdf of X+=max(X,0)
For x<0, F_{X+}(x)=0.
For x>=0:
$$
F_{X+}(x)=P(X+<=x)=P(X<=x)=F_X(x).
$$

#### S-Q8 (2.4): Chebyshev inequality
Apply Markov to Y=(X-EX)^2:
$$
P(|X-EX|>=t)=P(Y>=t^2) <= E[Y]/t^2 = Var(X)/t^2.
$$

#### S-Q9 (2.5): Exp(lambda)
(a) Normalization:
$$
\int_0^\infty \lambda e^{-\lambda x}dx=1.
$$
(b) CDF:
$$
F(x)=0 (x<0),\quad 1-e^{-\lambda x} (x>=0).
$$
Mean:
$$
E[X]=1/\lambda.
$$
(c) MGF:
$$
M_X(t)=\int_0^\infty e^{tx}\lambda e^{-\lambda x}dx=\frac{\lambda}{\lambda-t},\quad t<\lambda.
$$
(d) nth moment from MGF derivatives:
$$
E[X^n]=n!/\lambda^n.
$$
(e)
$$
Var(X)=1/\lambda^2.
$$

---

### 8.3 Week 3 Exercises

#### S-Q10 (3.1): covariance properties
(i)
$$
Cov(aX,bY)=ab Cov(X,Y).
$$
(ii) Independence implies E[XY]=E[X]E[Y], so Cov=0.
(iii) Correlation bound follows from Cauchy-Schwarz:
$$
|Cov(X,Y)|<=sqrt{Var(X)Var(Y)} => |rho|<=1.
$$

#### S-Q11 (3.2): min of independent exponentials
For z>=0:
$$
P(min(X1,X2)>z)=P(X1>z)P(X2>z)=e^{-\lambda_1 z}e^{-\lambda_2 z}=e^{-(\lambda_1+\lambda_2)z}.
$$
Thus min ~ Exp(lambda1+lambda2).

#### S-Q12 (3.3): mgf of sum of independent RVs
$$
M_{\sum X_i}(t)=E[e^{t\sum X_i}] = E[\prod e^{tX_i}] = \prod E[e^{tX_i}] = \prod M_{X_i}(t).
$$

#### S-Q13 (3.4): sum of independent normals
MGF product gives normal with added means and variances:
$$
X1+X2 ~ N(\mu_1+\mu_2, \sigma_1^2+\sigma_2^2).
$$

#### S-Q14 (3.5): variance of sum
Expand:
$$
Var\left(\sum_i X_i\right)=E\left[(\sum_i (X_i-E[X_i]))^2\right]
=\sum_i Var(X_i)+\sum_{i\ne j}Cov(X_i,X_j).
$$
If pairwise uncorrelated, covariance terms vanish.

---

### 8.4 Week 4 Exercises

#### S-Q15 (4.1): convolution formula
For independent continuous X,Y:
$$
F_{X+Y}(z)=\int P(Y<=z-x)f_X(x)dx = \int F_Y(z-x)f_X(x)dx.
$$
Differentiate in z (interchange justified) to get
$$
f_{X+Y}(z)=\int f_X(x)f_Y(z-x)dx.
$$

#### S-Q16 (4.2): normalized sample mean under normality
If Xi iid N(mu,sigma^2), then Xbar_n is exactly N(mu,sigma^2/n), so
$$
Z_n=(Xbar_n-mu)/(sigma/\sqrt n) ~ N(0,1).
$$

#### S-Q17 (4.3): L1 convergence implies expectation convergence
If X_n -> X in L1, then E|X_n-X|->0.
Use
$$
|E[X_n]-E[X]|<=E|X_n-X|->0.
$$

#### S-Q18 (4.4): Poisson(1/n)
(a) For eps>0,
$$
P(|X_n|>eps) <= P(X_n>=1)=1-e^{-1/n}->0,
$$
so X_n ->P 0.
(b) Y_n=nX_n:
$$
P(|Y_n|>eps)=P(X_n>=1)=1-e^{-1/n}->0,
$$
so Y_n ->P 0 as well.
Yet
$$
E|Y_n|=nE[X_n]=1,
$$
so not L1 to 0. Therefore convergence in probability does not imply L1 convergence.

#### S-Q19 (4.5): Monte Carlo LLN
U_i iid Uniform[0,1], bounded measurable f.
Then f(U_i) iid integrable with mean int_0^1 f(x)dx.
By strong LLN:
$$
\frac1n\sum_{i=1}^n f(U_i) -> a.s. \int_0^1 f(x)dx.
$$

---

### 8.5 Week 5 Exercises

#### S-Q20 (5.1): counterexample X_n d-> X does not imply X_n ->P X
Let X be nondegenerate symmetric, and define:
- X_{2n}=X,
- X_{2n+1}=-X.
Then each X_n has same distribution as X, so X_n d-> X.
But
$$
P(|X_{2n+1}-X|>eps)=P(|-X-X|>eps)=P(2|X|>eps)
$$
not ->0 generally. So not convergence in probability.

#### S-Q21 (5.2): gamma moments and Slutsky product
Xi iid Gamma(alpha,beta).
(a)
$$
E[X]=alpha/beta,\quad Var(X)=alpha/beta^2.
$$
(b) If Y_n ->P beta and Xbar_n ->P alpha/beta (LLN), then by continuous mapping/Slutsky:
$$
Y_n Xbar_n ->P alpha.
$$

#### S-Q22 (5.3): limit law of T_n with two Poisson samples
Let Xbar_n and Ybar_n from independent Poi(lambda) samples.
By joint CLT:
$$
\sqrt n (Xbar_n-Ybar_n) -> N(0,2lambda).
$$
Denominator sqrt(Xbar_n+Ybar_n)-> sqrt(2lambda) in probability.
Hence
$$
T_n -> N(0,1).
$$

#### S-Q23 (5.4): n*min(X1..Xn) -> Exp(lambda)
For y>=0:
$$
P(n min_i X_i > y)=P(min_i X_i > y/n)=[1-F(y/n)]^n.
$$
As y/n->0 and F'(0+)=lambda,
$$
F(y/n)=lambda y/n + o(1/n)
$$
so
$$
[1-lambda y/n+o(1/n)]^n -> e^{-lambda y}.
$$
Thus limit distribution Exp(lambda).

---

### 8.6 Week 8 Exercises

#### S-Q24 (8.1): CI [Xbar +/- 1/sqrt(alpha n)] has level >=1-alpha
Given E[X1]=theta, Var(X1)=1.
Then Var(Xbar)=1/n.
By Chebyshev:
$$
P(|Xbar-theta|>=1/\sqrt{alpha n}) <= \frac{1/n}{1/(alpha n)}=alpha.
$$
Hence coverage >= 1-alpha.

#### S-Q25 (8.2): asymptotic CI from asymptotic normal estimator
If (hat theta_n-theta)/sigma_n -> N(0,1), then
$$
P\left(-z_{1-alpha/2} <= \frac{hat\theta_n-\theta}{\sigma_n} <= z_{1-alpha/2}\right) -> 1-alpha.
$$
Equivalent interval:
$$
[hat\theta_n - sigma_n z_{1-alpha/2},\ hat\theta_n + sigma_n z_{1-alpha/2}].
$$

#### S-Q26 (8.3): Bernoulli MLE and CI
(1) MLE:
$$
hat p = Xbar.
$$
(2) Asymptotic CI:
$$
hat p +/- z_{1-alpha/2} \sqrt{hat p(1-hat p)/n}.
$$
(3) Data {1,0,1,1,1,0,0,1,0}: n=9, hat p=5/9.
Approx 95% CI:
$$
0.5556 +/- 1.96*\sqrt{0.5556*0.4444/9}
=0.5556 +/- 0.3246
$$
=> [0.2310, 0.8802].

#### S-Q27 (8.4): linear model MLE equals least squares
Model Yi = x_i^T beta + eps_i, eps_i~N(0,sigma^2), sigma known.
Log-lik:
$$
\ell(beta)=const - (1/(2sigma^2))\sum (Yi-x_i^T beta)^2.
$$
Maximizing ell equivalent to minimizing SSE, hence MLE=OLS estimator.
Optional explicit formula (if X^TX invertible):
$$
hat beta=(X^TX)^{-1}X^TY.
$$

---

### 8.7 Week 9 Exercises

#### S-Q28 (Exercise 0) Bernoulli repeat
Same as S-Q26.

#### S-Q29 (9.1): Uniform[0,theta]
Likelihood:
$$
L(theta)=theta^{-n} 1_{theta>=x_(n)}.
$$
So MLE is
$$
hat theta_n = X_(n).
$$
For t>=0:
$$
P(n(theta-hat\theta_n)<=t)=P(hat\theta_n >= theta-t/n)
=1-P(all Xi < theta-t/n)
$$
$$
=1-((theta-t/n)/theta)^n -> 1-e^{-t/theta}.
$$
Hence n(theta-hat theta_n) -> Exp(1/theta), non-normal asymptotic.

#### S-Q30 (9.2): normal with unknown mu,sigma MLEs
From log-likelihood, score equations give
$$
hat\mu = Xbar,
\quad
hat\sigma^2 = (1/n)\sum (Xi-Xbar)^2.
$$
Check Hessian at optimizer is negative definite to verify local maximum.

#### S-Q31 (9.3): information identity
Score S(theta;X)=d/dtheta log f(X;theta), E[S]=0.
Differentiate E[S]=0 under regularity:
$$
0 = d/dtheta E[S] = E[dS/dtheta] + E[S^2].
$$
Thus
$$
Var(S)=E[S^2]= -E[dS/dtheta].
$$

---

### 8.8 Week 10 Exercises

#### S-Q32 (10.1.1): Fisher information for Exp(theta)
For one X:
$$
\ell(theta)=\log theta - theta X,
$$
$$
\ell'(theta)=1/theta - X,
\quad
\ell''(theta)=-1/theta^2.
$$
So
$$
I_1(theta)= -E[\ell''] = 1/theta^2,
\quad I_n(theta)=n/theta^2.
$$

#### S-Q33 (10.1.2): asymptotic CI for theta using MLE
MLE hat theta=1/Xbar.
Asymptotic variance of hat theta: theta^2/n.
Plug-in CI:
$$
hat theta +/- z_{1-alpha/2} (hat theta/\sqrt n).
$$

#### S-Q34 (10.1.3): CI for 1/theta via delta method
Set g(theta)=1/theta, g'(theta)=-1/theta^2.
If sqrt(n)(hat theta-theta)->N(0,theta^2), then
$$
sqrt(n)(g(hat theta)-g(theta))->N(0, (1/theta^4)*theta^2)=N(0,1/theta^2).
$$
Equivalent parameter is mean mu=1/theta, which can also be estimated directly by Xbar, yielding same asymptotic CI.

#### S-Q35 (10.2 optional): Fisher information matrix in linear model
From log-likelihood Hessian:
$$
-\partial^2 \ell / \partial beta \partial beta^T = (1/sigma^2)\sum x_i x_i^T,
$$
thus
$$
I_n(beta)= (1/sigma^2) X^TX.
$$

#### S-Q36 (10.3): one-sided vs two-sided tests
Test 1:
$$
phi_1=1\{\sqrt n Xbar > sigma z_{1-alpha}\}
$$
has size alpha under H0:mu=0.
Power:
$$
beta_1(mu)=1-\Phi(z_{1-alpha}-\sqrt n mu/sigma).
$$
Test 2:
$$
phi_2=1\{|\sqrt n Xbar| > sigma z_{1-alpha/2}\}
$$
Power:
$$
beta_2(mu)=1-\Phi(z_{1-alpha/2}-\sqrt n mu/sigma)+\Phi(-z_{1-alpha/2}-\sqrt n mu/sigma).
$$
For mu>0, beta_1(mu)>beta_2(mu) generally (one-sided test is more powerful in the directed alternative).

---

### 8.9 Week 11 Exercises

#### S-Q37 (11.1): test inversion gives confidence set
If phi(X)=1{T_n in R_alpha(theta0)} has size alpha, then acceptance event A(theta0)= {T_n notin R_alpha(theta0)}.
Define
$$
C_n(X)=\{theta0: X in A(theta0)\}.
$$
Then
$$
P_theta(theta in C_n(X)) = P_theta(X in A(theta)) >= 1-alpha.
$$
Hence C_n is a (1-alpha) CI.

#### S-Q38 (11.2): asymptotically most powerful test for Bernoulli p=1/2 vs p=1/5
Likelihood ratio monotone in S_n=sum Xi; smaller S_n favors p=1/5.
So reject H0 for S_n <= c_n.
Choose c_n so asymptotic size under p=1/2 is alpha via CLT:
$$
\frac{S_n-n/2}{\sqrt{n/4}} <= z_alpha.
$$
This is asymptotic NP-optimal among size-alpha tests.

#### S-Q39 (11.3): GLR for Exp(theta)
Statistic given:
$$
T_n = 2n(Xbar theta0 -1) - 2n \log(Xbar theta0).
$$
By Wilks theorem, under H0,
$$
T_n -> chi^2_1,
$$
so rejection rule T_n >= chi^2_{1,1-alpha} has asymptotic size alpha.

#### S-Q40 (11.4): one-sample t-test equivalent to GLR in normal model with unknown sigma
For H0:mu=mu0 vs H1:mu!=mu0 with unknown sigma,
GLR algebra simplifies to monotone function of
$$
|\sqrt n (Xbar-mu0)/S|.
$$
Therefore GLR rejects exactly when t-test rejects, so tests are equivalent and share same power function.

---

### 8.10 Examiner expectations and common mistakes

**What examiners want**
1. Correct model statement and parameter space.
2. Full derivation steps (not just final formula).
3. Correct asymptotic theorem usage and conditions.
4. Clear final interpretation.

**Frequent mistakes**
- writing test statistic without null distribution,
- mixing convergence modes,
- dropping support constraints,
- missing second-derivative/Hessian check in MLE problems.

Use the above solved bank as your full-mark template.

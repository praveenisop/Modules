# Algorithmic Trading and High Frequency Trading - Master Learning System (Gold Medal Track)

> Source coverage basis: `Algorithmic and High Frequency Trading/4AHFT_handout.pdf` (31 pages, OCR extracted in this repo).
> This document teaches from zero, then builds to exam and interview level.

---

## Complete Source Coverage Ledger (No topic skipped)

The handout covers the following topic tree, and this master note expands every branch:

1. Motivation and quant career positioning
2. DP: Probability and Algorithms
3. Quadratic variations
4. Pathwise calculus
5. Continuous-time trading
6. Portfolio algorithms
7. Optimal control
8. Microstructure orientation
9. Optimal execution
10. Market making orientation

The examples and prompts in the handout (including Bellman principle prompts, HJB exercises, and optimal execution derivations) are integrated into worked examples and guided practice below.

---

## 1) Foundation Building (from zero level)

### 1.1 Intuition first: why this subject exists

Financial markets are not static spreadsheets. They are dynamic systems where:
- prices change continuously,
- your action changes your future opportunities,
- your counterparties react,
- time itself is a resource.

So one-shot formulas are not enough. You need **sequential decision mathematics**.

Algorithmic trading exists because you must answer:
1. What action should I take now?
2. How does this action change my future value?
3. What is the optimal policy over the full horizon, not just this instant?

This is exactly the logic of dynamic programming and stochastic control.

### 1.2 Real-world relevance (finance and data science)

- **Execution desks**: liquidate large positions with minimal impact.
- **Market making desks**: quote bid/ask while controlling inventory risk.
- **Portfolio systems**: rebalance under transaction costs and drawdown limits.
- **Risk engines**: compute pathwise PnL and stress outcomes.
- **ML-to-trading bridge**: convert predictive scores into controlled position updates.

### 1.3 Beginner analogy

Think of a long road trip with limited fuel and uncertain traffic:
- state = current location, fuel, time remaining,
- action = speed and route choice,
- objective = reach destination with minimal cost/risk.

Trading is the same structure:
- state = price, inventory, volatility, time,
- action = trade size/speed,
- objective = maximize risk-adjusted outcome.

### 1.4 Minimal prerequisites bridge

If this is your first exposure, use this sequence:
1. probability and expectation,
2. recursion and DP,
3. calculus and Taylor expansion,
4. stochastic/pathwise integral intuition,
5. constrained optimization.

We will build each piece explicitly.

---

## 2) Core Theory (layered explanation)

### 2.1 Dynamic Programming (DP): the backbone

#### Definition
DP solves optimization problems where decisions occur over stages and future value depends on current state and action.

#### Bellman's principle (plain language)
If your total policy is optimal, then from any intermediate time onward the remaining policy must also be optimal for that subproblem.

#### Formal setup (discrete-time)
Let:
- $X_t$ = state at time $t$,
- $a_t$ = action,
- $r_t(X_t,a_t)$ = immediate reward,
- $g(X_T)$ = terminal reward.

Define value function:

$$
V_t(x) = \sup_{a_t,\ldots,a_{T-1}} \mathbb{E}\left[\sum_{s=t}^{T-1} r_s(X_s,a_s) + g(X_T) \mid X_t=x\right].
$$

Bellman recursion:

$$
V_t(x)=\sup_{a\in\mathcal{A}_t} \left\{r_t(x,a) + \mathbb{E}\left[V_{t+1}(X_{t+1})\mid X_t=x,a_t=a\right]\right\},
$$

with boundary $V_T(x)=g(x)$.

#### Why this is mathematically valid (step-by-step)
1. Split objective into current step and future steps.
2. Conditional on current action, future optimal value is by definition $V_{t+1}$.
3. Optimize current action.

That is Bellman's principle written as an equation.

---

### 2.2 DP in algorithmic interview-style problems

#### Example structure 1: Fibonacci
Naive recursion:

$$
F(n)=F(n-1)+F(n-2)
$$

creates repeated subproblems.

DP version stores previously solved states, reducing complexity from exponential to linear.

#### Example structure 2: Coin-change (appears in handout)
Let $W(n,m)$ = number of ways to form amount $n$ with first $m$ coin types.

Partition all ways into disjoint groups:
- no use of coin $m$: $W(n,m-1)$,
- use at least one coin $m$: remove one coin $m$ then count $W(n-c_m,m)$.

Hence:

$$
W(n,m)=W(n,m-1)+W(n-c_m,m).
$$

Boundary conditions:

$$
W(0,m)=1,\quad W(n,0)=0\ (n>0),\quad W(n,m)=0\ (n<0).
$$

This is a complete recurrence with no hidden step.

---

### 2.3 Why rough paths force new calculus: quadratic variation

Classical Riemann-Stieltjes integration works well for bounded variation paths. But high-frequency price paths often behave too rough for this framework.

#### Time partitions
For horizon $[0,T]$, define partition sequence

$$
\pi^n:0=t^n_0<t^n_1<\cdots<t^n_{k_n}=T,
$$

with mesh

$$
|\pi^n| = \max_i |t^n_i - t^n_{i-1}| \to 0.
$$

#### Quadratic variation definition
A continuous path $x$ has finite quadratic variation along $(\pi^n)$ if

$$
[x]_t := \lim_{n\to\infty} \sum_{t^n_i\le t} (x(t^n_i)-x(t^n_{i-1}))^2
$$

exists for each $t$ and yields a continuous function.

#### Visual explanation (diagram described)
- **Graph A**: smooth curve. Partition increments shrink linearly; squared increments shrink faster; cumulative squared sum goes to 0.
- **Graph B**: jagged rough path. Even tiny increments fluctuate enough that squared increments accumulate to a nonzero limit.

Quadratic variation measures this roughness accumulation.

---

### 2.4 Quadratic covariation

For two paths $x,y$:

$$
[x,y]_t := \lim_{n\to\infty} \sum_{t^n_i\le t} \Delta x_i \Delta y_i.
$$

Polarization identity:

$$
[x,y]_t = \frac{1}{2}\left([x+y]_t-[x]_t-[y]_t\right).
$$

Why useful:
- decomposes cross-interaction terms,
- appears in multi-factor hedging and pathwise product rules.

---

### 2.5 Pathwise Ito/Follmer expansion

For $f\in C^2$ and path $x$ with finite QV:

$$
f(x_t)-f(x_0)=\int_0^t f'(x_{s-})\,dx_s + \frac{1}{2}\int_0^t f''(x_{s-})\,d[x]_s.
$$

#### Derivation skeleton (all steps explained)
1. Partition interval and apply second-order Taylor to each increment:
   $$
   \Delta f_i = f'(x_{i-1})\Delta x_i + \frac{1}{2}f''(x_{i-1})(\Delta x_i)^2 + r_i.
   $$
2. Sum over all intervals.
3. First term converges to pathwise integral.
4. Second term converges to QV integral.
5. Remainders vanish under smoothness/modulus-of-continuity assumptions.

This is the exact logic behind handout pathwise calculus pages.

---

### 2.6 Continuous-time trading and self-financing

Define:
- stock price $x_t$,
- stock holding $\phi_t$,
- cash holding $\psi_t$,
- portfolio value $V_t=\phi_t x_t + \psi_t$.

Self-financing condition:

$$
dV_t = \phi_t\,dx_t.
$$

Integrated form:

$$
V_t = V_0 + \int_0^t \phi_s\,dx_s.
$$

Interpretation:
- no external cash injection,
- all value change is due to held positions and market moves.

If not self-financing, PnL comparisons are meaningless because external cash contaminates performance.

---

### 2.7 Replication and Black-Scholes PDE from pathwise logic

Suppose smooth value function $V(t,x)$ and model-implied pathwise QV

$$
d[x]_t = \sigma^2 x_t^2 dt.
$$

Apply Ito expansion:

$$
dV = \partial_tV\,dt + \partial_xV\,dx + \frac{1}{2}\partial_{xx}V\,d[x]_t
= \left(\partial_tV + \frac{1}{2}\sigma^2x^2\partial_{xx}V\right)dt + \partial_xV\,dx.
$$

For replication by self-financing strategy, require $dV=\phi\,dx$.
Thus:

- hedge ratio: $\phi = \partial_xV$,
- PDE drift consistency:

$$
\partial_tV + \frac{1}{2}\sigma^2x^2\partial_{xx}V = 0.
$$

This is the handout's simplified Black-Scholes route.

---

### 2.8 Portfolio algorithms and growth decomposition

For asset $i$ in period $t$:

$$
R_t^{(i)} = \frac{X_t^{(i)} - X_{t-1}^{(i)}}{X_{t-1}^{(i)}}.
$$

With allocation vector $\theta_t$ on simplex:

$$
G_t = 1 + \sum_{i=1}^m \theta_t^{(i)}R_t^{(i)},
$$

$$
V_T = V_0\prod_{t=1}^{T} G_t,
$$

$$
\log V_T = \log V_0 + \sum_{t=1}^{T} \log G_t.
$$

This log-additive form is crucial for regret bounds, Kelly-style approximations, and online portfolio learning.

#### Maximum drawdown

$$
V_t^* = \max_{s\le t} V_s,
\quad
D_t = V_t^* - V_t,
\quad
MDD_T = \max_{s\le T} D_s.
$$

Drawdown captures path-risk ignored by average return.

---

### 2.9 Optimal control and HJB

Generic control objective:

$$
V(t,x)=\sup_{a_{[t,T]}} \mathbb{E}_{t,x}\left[\int_t^T q(s,X_s,a_s)\,ds + h(X_T)\right].
$$

If state follows

$$
dX_s = \mu(s,X_s,a_s)ds + \sigma(s,X_s,a_s)dW_s,
$$

HJB equation is

$$
\partial_tV + \sup_a\left\{ q(t,x,a) + \mu(t,x,a)\partial_xV + \frac{1}{2}\sigma^2(t,x,a)\partial_{xx}V \right\}=0,
$$

with terminal condition

$$
V(T,x)=h(x).
$$

This is Bellman recursion in infinitesimal time.

---

### 2.10 Optimal execution from handout

State/control definitions in handout notation:
- inventory $q_t$,
- speed $a_t$,
- mid-price $x_t$,
- execution price $z_t$,
- cash $y_t$.

Inventory liquidation:

$$
dq_t=-a_tdt,
\quad q_T=0.
$$

Temporary impact model:

$$
z_t = x_t - A/2 - f(a_t).
$$

PnL over $[t,T]$:

$$
PnL_{t,T}=\int_t^T z_s a_s ds
=\int_t^T\left(x_s - A/2 - f(a_s)\right)a_s ds.
$$

For linear impact $f(a)=\kappa a$, HJB Hamiltonian becomes quadratic in $a$, giving closed-form first-order condition and (under simplified assumptions) constant-rate liquidation:

$$
a_t^*=\frac{q_0}{T}
$$

(TWAP), exactly highlighted in the handout.

---

### 2.11 Market making orientation

The handout introduces market making as a related optimal-control problem:
- controls: bid/ask quote levels and sizes,
- objective: capture spread,
- constraints: inventory risk and adverse selection.

So optimal execution and market making are two variants of controlled trading under microstructure frictions.

---

## 3) Worked Examples (VERY IMPORTANT)

### Example 1 (basic): optional reroll dice game

A fair die pays face value. Player can reroll once after seeing first outcome.

Step 1: continuation value (if reroll):

$$
\mathbb E[D] = \frac{1+2+3+4+5+6}{6}=3.5.
$$

Step 2: optimal decision rule:
- keep if observed $x\ge 4$,
- reroll if $x\in\{1,2,3\}$.

Step 3: fair game value:

$$
V=\frac{1}{6}(3.5+3.5+3.5+4+5+6)=4.25.
$$

Reasoning: Bellman stop/continue decomposition.

---

### Example 2 (basic-intermediate): coin change recurrence and computation

Take coins $\{1,2,5,10\}$ and amount 100.

State: $W(n,m)$.
Recurrence and boundaries from Section 2.2.

Bottom-up tabulation gives:

$$
W(100,4)=2156.
$$

Why this is exam-relevant:
- tests state design,
- tests recursion correctness,
- tests boundary logic.

---

### Example 3 (intermediate): smooth path implies zero QV

Let $x\in C^1([0,T])$.
By mean-value theorem, for each increment:

$$
\Delta x_i = x'(\xi_i)\Delta t_i.
$$

Then

$$
\sum_i (\Delta x_i)^2 \le \|x'\|_\infty^2\sum_i (\Delta t_i)^2
\le \|x'\|_\infty^2 |\pi^n| \sum_i\Delta t_i
=\|x'\|_\infty^2 |\pi^n|T \to 0.
$$

Hence $[x]_t=0$.

---

### Example 4 (intermediate): derive hedging ratio from PDE matching

From Ito:

$$
dV = \left(V_t + \frac{1}{2}\sigma^2x^2V_{xx}\right)dt + V_xdx.
$$

Self-financing target $dV=\phi dx$ gives

$$
\phi=V_x,
$$

and

$$
V_t + \frac{1}{2}\sigma^2x^2V_{xx}=0.
$$

Interpretation: hedge is local sensitivity; PDE enforces dynamic consistency.

---

### Example 5 (advanced): execution HJB first-order condition

Assume Hamiltonian term:

$$
\mathcal{H}(a)=a(x-A/2)-\kappa a^2-aV_q.
$$

Differentiate:

$$
\frac{d\mathcal{H}}{da}=x-A/2-2\kappa a-V_q.
$$

FOC gives

$$
a^*=\frac{x-A/2-V_q}{2\kappa}.
$$

Second derivative $-2\kappa<0$ confirms maximum.

This is the standard control step hidden inside many optimal execution exam questions.

---

## 4) Guided Practice

> This section maps directly to handout prompts and examples. For each item, full reasoning path and grading expectations are included.

### 4.1 DP and algorithmic reasoning

#### GP-1: Show Bellman principle on finite horizon

Task:
- start with full objective,
- split at one step,
- derive recursion.

Solution steps:
1. Write $V_t$ definition.
2. Expand sum as current reward + future sum.
3. Condition on first action.
4. Identify continuation as $V_{t+1}$.
5. Apply supremum.

Common mistakes:
- forgetting conditioning variable,
- omitting terminal condition.

Examiner expects:
- clean notation,
- explicit boundary $V_T$.

#### GP-2: Coin-change recurrence proof

Task:
Prove $W(n,m)=W(n,m-1)+W(n-c_m,m)$.

Solution:
- partition feasible set into no-$c_m$ and at-least-one-$c_m$.
- prove disjointness and completeness.

Common mistake:
- double counting combinations by order.

---

### 4.2 Quadratic variation and pathwise calculus

#### GP-3: Define finite QV precisely

Must include:
- partition sequence,
- mesh condition,
- pointwise (or uniform where relevant) convergence.

#### GP-4: Prove polarization identity

Use:

$$
(\Delta(x+y))^2=(\Delta x)^2+(\Delta y)^2+2\Delta x\Delta y.
$$

Sum, pass to limit, rearrange.

#### GP-5: Derive pathwise Ito expansion skeleton

- second-order Taylor on each increment,
- sum terms,
- identify integral limits.

Common mistakes:
- skipping remainder control argument,
- mixing classical stochastic Ito assumptions with pathwise setup.

---

### 4.3 Continuous-time trading and replication

#### GP-6: Self-financing verification
Given candidate $(\phi,\psi)$, show that all value change is from $\phi dx$ and derive integral form.

#### GP-7: Replication equation
Solve for $(V_0,\phi)$ in

$$
H(x_T)=V_0+\int_0^T \phi_s dx_s.
$$

Explain why replication is pathwise identity, not average equality.

#### GP-8: Derive simplified BS PDE
Follow coefficient matching step-by-step.

Examiner expectations:
- assumptions listed before derivation,
- hedge ratio interpretation included.

---

### 4.4 Optimal control and HJB practice (handout Q1-Q5 style)

#### GP-9: Bellman to HJB limit derivation
- write one-step Bellman over $[t,t+h]$,
- apply Ito to continuation,
- divide by $h$ and pass $h\downarrow0$.

#### GP-10: Solve simple Hamiltonian maximization
Given specific $q(t,x,a)$ and $\sigma(t,a)$, compute optimizer $a^*(t,x)$.

#### GP-11: Include drift extension
For

$$
dx_t=\mu(t,x_t,a_t)dt+\sigma(t,x_t,a_t)dW_t,
$$

show HJB acquires term $\mu V_x$.

Common mistakes:
- sign errors in control term,
- not enforcing terminal condition,
- not checking second-order condition for maximum.

---

### 4.5 Optimal execution and market making practice

#### GP-12: Formulate liquidation objective
State all variables and constraints clearly.

#### GP-13: Derive impacted PnL
Substitute execution price model and simplify integral expression.

#### GP-14: Derive FOC and TWAP benchmark
Show how linear-impact simplification leads to constant speed under benchmark assumptions.

#### GP-15: Market making conceptual derivation
Describe objective decomposition:
- spread capture term,
- inventory penalty term,
- adverse-selection risk term.

Examiner expects:
- economic interpretation alongside PDE/control equations.

---

## 5) Advanced Insights

### 5.1 Intuition hacks
1. Value function is a compressed summary of all future choices.
2. QV is to rough paths what derivative is to smooth paths.
3. Self-financing is accounting law, not optional modeling style.
4. HJB is Bellman recursion in differential form.
5. Execution optimization is inventory-time-impact geometry.

### 5.2 Cross-subject connections
- Statistical inference gives parameter estimation tools for impact/volatility calibration.
- Bayesian methods provide uncertainty-aware control updates.
- Algorithmic control consumes both inference and market microstructure.

### 5.3 Practical shortcuts
- If Hamiltonian is quadratic in $a$, optimize by complete-square/FOC quickly.
- In PDE derivations, audit units and signs to catch algebra errors.
- In recursion problems, define state before writing equations.

---

## 6) Exam Strategy Section

### 6.1 Most important topics
1. Bellman principle and recursion derivation
2. Pathwise Ito + quadratic variation definitions
3. Self-financing and BS PDE derivation
4. HJB setup and control optimizer derivation
5. Optimal execution with impact and TWAP benchmark
6. Drawdown and portfolio-growth decomposition

### 6.2 Question patterns
- Derive + interpret
- Formulate state-control-value problem
- Prove identity from definitions
- Discuss assumptions and practical limitations

### 6.3 Time management strategy
- First 10%: scan, rank by confidence.
- Next 55%: derivation-heavy questions first.
- Next 25%: medium confidence questions with partial-credit structure.
- Final 10%: notation/sign/boundary-condition check.

### 6.4 Common mistakes and how to avoid

1. Missing terminal conditions
   - fix: always write boundary condition before solving recursion/PDE.
2. Sign errors in inventory dynamics
   - fix: for liquidation, lock in $dq_t=-a_tdt$.
3. Formula dumping without assumptions
   - fix: state model assumptions explicitly.
4. No economic interpretation
   - fix: one sentence after each derivation: what does the term mean?

---

## 7) Summary Sheets

### 7.1 Formula sheet

#### Bellman recursion
$$
V_t(x)=\sup_a\{r_t(x,a)+\mathbb{E}[V_{t+1}(X_{t+1})\mid X_t=x,a_t=a]\},\quad V_T=g.
$$

#### Quadratic variation
$$
[x]_t=\lim_{n\to\infty}\sum_{t^n_i\le t}(\Delta x_i)^2.
$$

#### Pathwise Ito/Follmer
$$
f(x_t)-f(x_0)=\int_0^t f'(x_{s-})dx_s+\frac12\int_0^t f''(x_{s-})d[x]_s.
$$

#### Self-financing
$$
dV_t=\phi_tdx_t,
\quad
V_t=V_0+\int_0^t\phi_sdx_s.
$$

#### Simplified BS-type PDE
$$
V_t+\frac12\sigma^2x^2V_{xx}=0,
\quad
\phi=V_x.
$$

#### Drawdown
$$
V_t^*=\max_{s\le t}V_s,
\quad
D_t=V_t^*-V_t,
\quad
MDD_T=\max_{s\le T}D_s.
$$

#### Execution model
$$
dq_t=-a_tdt,
\quad z_t=x_t-A/2-f(a_t),
\quad PnL_{t,T}=\int_t^T z_sa_s ds.
$$

### 7.2 Key concepts sheet

- Sequential optimization requires value functions.
- Rough paths require quadratic variation machinery.
- Trading PnL requires self-financing discipline.
- Control synthesis requires HJB + boundary conditions.
- Microstructure friction turns naive trading into constrained optimization.

### 7.3 Last-day revision sheet

1. Re-derive Bellman recursion from definition in 10 minutes.
2. Re-derive simplified BS PDE in 15 minutes.
3. Write full optimal execution setup from memory in 10 minutes.
4. Solve one Hamiltonian optimizer question in 10 minutes.
5. Memorize top 15 formulas with assumptions.

---

## Final note
This master document is designed to be self-sufficient for first-time learners and strong enough for top-rank exam performance when combined with timed problem-solving discipline.


---

## 8) Complete Handout Prompt Bank (fully explained)

This section expands the explicit prompts and implied exam-style tasks from the handout into full-mark solutions.

### AHFT-Q1. Bellman principle from first principles

**Question.** Show how Bellman's principle gives a recursive equation for a finite-horizon sequential decision problem.

**Step-by-step solution.**
1. Define objective from time t:
   $$
   J_t(a_t,\ldots,a_{T-1}) = E\left[\sum_{s=t}^{T-1} r_s(X_s,a_s) + g(X_T) \mid X_t=x\right].
   $$
2. Split sum into first step and remaining steps:
   $$
   J_t = E[r_t(X_t,a_t) + \sum_{s=t+1}^{T-1} r_s(X_s,a_s) + g(X_T)\mid X_t=x].
   $$
3. For any chosen first action a, the best achievable continuation value is by definition V_{t+1}(X_{t+1}).
4. Therefore,
   $$
   V_t(x)=\sup_{a\in A_t}\{r_t(x,a)+E[V_{t+1}(X_{t+1})\mid X_t=x,a_t=a]\}.
   $$
5. Terminal condition: V_T(x)=g(x).

**Why this works.** The future is summarized by V_{t+1}; that is the compression principle of DP.

---

### AHFT-Q2. Coin-change recurrence proof (full)

**Question.** Prove recurrence W(n,m)=W(n,m-1)+W(n-c_m,m).

**Step-by-step solution.**
1. Let S(n,m) be the set of all valid combinations making amount n using first m coin types.
2. Partition S(n,m) into two disjoint subsets:
   - A: combinations with zero coin m,
   - B: combinations with at least one coin m.
3. Count A: exactly W(n,m-1).
4. For B: remove one coin m from each element of B. This gives a bijection to combinations making n-c_m with first m coin types, so |B|=W(n-c_m,m).
5. Therefore |S(n,m)|=|A|+|B| and recurrence follows.

**Boundary conditions (must be stated for full marks):**
- W(0,m)=1,
- W(n,0)=0 for n>0,
- W(n,m)=0 for n<0.

---

### AHFT-Q3. Why naive recursion fails in interview coding

**Question.** Explain why recursive Fibonacci implementation is poor and provide a corrected design.

**Solution.**
- Naive recursion recomputes same nodes repeatedly.
- Time complexity grows exponentially.
- DP memoization or bottom-up table removes duplicate work.
- Complexity becomes O(n), memory O(1) with rolling variables.

**Examiner expectation.** You must mention both correctness and complexity reduction.

---

### AHFT-Q4. Define finite quadratic variation precisely

A continuous path x has finite QV along partitions (pi^n) if
$$
[x]_t = \lim_{n\to\infty} \sum_{t_i^n\le t} (x(t_i^n)-x(t_{i-1}^n))^2
$$
exists for each t and produces a continuous function of t.

**Common mistake:** giving only symbol [x]_t without partition and limit.

---

### AHFT-Q5. Prove smooth paths have zero QV

If x in C^1([0,T]), then for each increment, Delta x_i = x'(xi_i) Delta t_i.
Hence
$$
\sum (\Delta x_i)^2 \le ||x'||_\infty^2 \sum (\Delta t_i)^2
\le ||x'||_\infty^2 |\pi^n| \sum \Delta t_i
= ||x'||_\infty^2 |\pi^n| T \to 0.
$$
Thus [x]_t=0.

---

### AHFT-Q6. Pathwise Ito expansion derivation skeleton

1. Taylor:
$$
f(x_i)-f(x_{i-1}) = f'(x_{i-1})\Delta x_i + 0.5 f''(x_{i-1})(\Delta x_i)^2 + r_i.
$$
2. Sum over partition.
3. First sum -> pathwise integral.
4. Second sum -> integral against QV.
5. Remainder -> 0 under C^2 regularity and mesh refinement.

Final form:
$$
f(x_t)-f(x_0)=\int_0^t f'(x_{s-})dx_s + 0.5\int_0^t f''(x_{s-})d[x]_s.
$$

---

### AHFT-Q7. Self-financing identity proof

Portfolio value V_t = phi_t x_t + psi_t.
Self-financing means all changes are from held risky position, so dV_t=phi_t dx_t.
Integrate from 0 to t:
$$
V_t=V_0+\int_0^t phi_s dx_s.
$$

**Why crucial:** without this, reported trading performance can be artificially altered by cash injections.

---

### AHFT-Q8. Derive simplified Black-Scholes PDE

Assume smooth V(t,x) and d[x]_t=sigma^2 x_t^2 dt.
Ito:
$$
dV=(V_t+0.5 sigma^2 x^2 V_{xx})dt + V_x dx.
$$
Replication by self-financing requires dV = phi dx.
Coefficient matching:
- phi=V_x,
- V_t + 0.5 sigma^2 x^2 V_{xx}=0.

**Examiner expectation:** include both hedge ratio and PDE.

---

### AHFT-Q9. Drawdown definitions and interpretation

- Running peak: V_t^*=max_{s<=t}V_s
- Drawdown: D_t=V_t^*-V_t
- Maximum drawdown over horizon T:
  $$MDD_T=max_{s<=T}D_s.$$

Interpretation:
- D_t is current pain from past peak.
- MDD is worst realized peak-to-trough loss.

---

### AHFT-Q10. Derive HJB from Bellman on [t,t+h]

1. Bellman short-step:
$$
V(t,x)=\sup_a E\left[\int_t^{t+h} q(s,X_s,a_s)ds + V(t+h,X_{t+h})\mid X_t=x\right].
$$
2. Expand V(t+h,X_{t+h}) by Ito.
3. Subtract V(t,x), divide by h.
4. Take h->0.
5. Obtain
$$
V_t + \sup_a\{q + mu V_x + 0.5 sigma^2 V_{xx}\}=0,
$$
with terminal condition V(T,x)=h(x).

---

### AHFT-Q11. Optimal liquidation setup (from handout)

State/control:
- inventory q_t,
- speed a_t,
- mid-price x_t,
- execution price z_t.

Dynamics:
$$dq_t=-a_t dt,\quad q_T=0.$$
Execution price model:
$$z_t=x_t-A/2-f(a_t).$$
Objective:
$$
\max_a E\left[\int_0^T z_t a_t dt\right].
$$

---

### AHFT-Q12. Linear impact and TWAP benchmark

Take f(a)=kappa a and zero drift benchmark in x_t.
Hamiltonian term in a is concave quadratic, so first-order optimizer is linear in gradient/costate.
Under standard benchmark assumptions plus terminal inventory constraint, optimal schedule is uniform:
$$
a_t^*=q_0/T.$$
Hence
$$
q_t=q_0(1-t/T).
$$

This is TWAP.

---

### AHFT-Q13. Market making conceptual control model

State includes inventory and possibly short-term alpha/queue state.
Control includes bid and ask quotes and posted sizes.
Objective decomposition:
- spread capture gain,
- inventory risk penalty,
- adverse-selection penalty.

This is mathematically parallel to execution control but with two-sided quoting decisions.

---

### AHFT-Q14. Full-mark answer checklist for this module

For derivation questions, always include:
1. definition of state/action/value,
2. assumptions,
3. equation derivation steps,
4. final formula,
5. one-line interpretation in finance language.

Most lost marks come from skipping item 5.

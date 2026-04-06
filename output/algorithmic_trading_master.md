# Algorithmic Trading & High Frequency Trading - Master Learning System

> Module source: `Algorithmic and High Frequency Trading/4AHFT_handout.pdf` (31 pages, OCR extracted), plus topic references inside the handout to microstructure and market-making material.

---

## Extracted Syllabus (From Repository)

### A. Motivation and Positioning
- Why algorithmic trading careers are competitive (QT/QR/QD pathways)
- Why probability + algorithms + coding are tested repeatedly in interviews
- Decision-making mindset for long-horizon career preparation

### B. Dynamic Programming (DP), Probability, and Algorithms
- Bellman principle
- Bellman recursion/equation
- Time-sequential decision problems
- Interview-style disguised DP problems (e.g., Fibonacci recursion, frog/random-walk style hitting-time questions)
- Coin-change combinatorics via DP recursions

### C. Quadratic Variation and Pathwise Calculus
- Time partitions and mesh size
- Bounded variation (BV) vs unbounded variation paths
- Left-/right-Riemann (Stieltjes) constructions
- Quadratic variation and quadratic covariation
- Pathwise Ito/Follmer-style calculus

### D. Continuous-Time Trading
- Portfolio definition with stock/cash positions
- Self-financing condition
- Pathwise PnL representation
- Replication ideas
- Black-Scholes PDE derivation from self-financing + quadratic variation

### E. Portfolio Algorithms
- Multi-period returns and growth factors
- Constant allocation, rebalancing, transaction costs
- Aggregating algorithms (Vovk-style idea)
- Kelly-style growth approximation
- Maximum drawdown

### F. Optimal Control in Trading
- Value function construction via Bellman principle
- Derivation of HJB equations
- Boundary conditions and verification ideas

### G. Market Microstructure, Optimal Execution, Market Making
- Inventory-based execution problem setup
- Temporary price impact and execution price
- HJB for liquidation
- Linear-impact case and TWAP-style optimal speed
- Market making as control problem with bid/ask posting and inventory-risk trade-off

---

# 1) FOUNDATION (FROM ZERO)

## 1.1 Why this topic exists
Algorithmic trading exists because **manual decision speed, consistency, and scale are limited**. Markets evolve in milliseconds, and profitable execution often depends on:
1. A mathematically coherent decision rule,
2. A robust computational implementation,
3. Controlled risk under uncertainty and adversarial competition.

This module is not just "finance facts." It is a **mathematical decision science** course combining:
- probability,
- optimization,
- stochastic processes,
- numerical/algorithmic thinking,
- market structure.

## 1.2 Real-world applications (finance-centric)
- **Execution algorithms** for large institutional orders (minimizing impact and slippage).
- **Portfolio rebalancing engines** under transaction costs.
- **Market making**: continuously posting bid/ask quotes to earn spread while controlling inventory risk.
- **Intraday risk controls**: drawdown limits, kill switches, inventory caps.
- **Signal-to-decision pipelines**: converting noisy predictive signals into position sizing actions.

## 1.3 Intuition before math
A useful mental model:
- You observe a state (price, inventory, spread, volatility, time remaining).
- You choose an action (buy/sell speed, quote width, hold, rebalance).
- Your action changes future states and future opportunities.

So this is a **sequential decision problem**. The central principle:
> If the future policy is optimal from tomorrow onward, then today's decision should optimize today payoff + optimal continuation value.

That sentence is Bellman's principle in plain language.

---

# 2) CORE THEORY

## 2.1 Dynamic Programming and Bellman Principle

Consider finite-horizon times \(t=0,1,\dots,T\). State \(X_t\), control \(a_t\in\mathcal A_t\), reward \(r_t(X_t,a_t)\), terminal payoff \(g(X_T)\).

Define value function:
\[
V_t(x)=\sup_{a_t,\dots,a_{T-1}}\mathbb E\Big[\sum_{s=t}^{T-1} r_s(X_s,a_s)+g(X_T)\,\Big|\,X_t=x\Big].
\]

Bellman recursion:
\[
V_t(x)=\sup_{a\in\mathcal A_t}\left\{r_t(x,a)+\mathbb E\big[V_{t+1}(X_{t+1})\mid X_t=x,a_t=a\big]\right\},
\]
with boundary \(V_T(x)=g(x)\).

Why valid?
1. Split total objective into current reward + future rewards.
2. Conditional on current action, best possible future reward equals \(V_{t+1}(\cdot)\).
3. Optimize over current action.

This removes exponential brute force over all action sequences.

---

## 2.2 Coin-change recurrence (discrete DP archetype)

Let \(W(n,m)\): number of ways to form amount \(n\) using first \(m\) coin types \(c_1,\dots,c_m\).

Partition solutions into two disjoint sets:
- those using no \(c_m\): \(W(n,m-1)\),
- those using at least one \(c_m\): remove one \(c_m\), count \(W(n-c_m,m)\).

Hence recurrence:
\[
W(n,m)=W(n,m-1)+W(n-c_m,m),
\]
with boundary:
\[
W(0,m)=1,\quad W(n,0)=0\ (n>0),\quad W(n,m)=0\ (n<0).
\]

This directly appeared in module motivation as a DP interview skill template.

---

## 2.3 Pathwise calculus foundations

### 2.3.1 Time partitions
A partition of \([0,T]\):
\[
\pi^n:0=t_0^n<t_1^n<\cdots<t_{k_n}^n=T,
\]
mesh \(|\pi^n|=\max_i|t_i^n-t_{i-1}^n|\to0\).

### 2.3.2 Bounded variation (BV)
Total variation:
\[
\mathrm{TV}(x;[0,T])=\sup_{\pi}\sum_i|x(t_i)-x(t_{i-1})|.
\]
If finite, \(x\) is BV. Classical Riemann-Stieltjes integrals are stable with BV integrators.

### 2.3.3 Why quadratic variation matters in finance
Empirical price paths are rough; finite variation often fails at high resolution. So define quadratic variation along \((\pi^n)\):
\[
[x]_t:=\lim_{n\to\infty}\sum_{t_i^n\le t}\big(x(t_i^n)-x(t_{i-1}^n)\big)^2,
\]
if limit exists (continuous in \(t\)).

Interpretation: \([x]_t\) measures path roughness / accumulated variance-like activity.

### 2.3.4 Quadratic covariation
\[
[x,y]_t:=\lim_{n\to\infty}\sum_{t_i^n\le t}\Delta x_i\Delta y_i.
\]
Polarization:
\[
[x,y]_t=\frac12\big([x+y]_t-[x]_t-[y]_t\big).
\]

---

## 2.4 Pathwise Ito/Follmer expansion
For \(f\in C^2\), path \(x\) with finite QV:
\[
f(x_t)-f(x_0)=\int_0^t f'(x_{s-})\,dx_s + \frac12\int_0^t f''(x_{s-})\,d[x]_s.
\]

Key derivation skeleton:
1. Taylor on each partition increment:
   \(\Delta f \approx f'\Delta x + \tfrac12 f''(\Delta x)^2 + r\).
2. Sum over partition.
3. First-order term \(\to\) pathwise integral.
4. Second-order term \(\to\) quadratic variation integral.
5. Remainder \(\to0\) by continuity/smoothness assumptions.

This is the mathematical bridge from rough price paths to computable PnL dynamics.

---

## 2.5 Continuous-time trading and self-financing
Let stock price \(x_t\), stock holding \(\phi_t\), cash \(\psi_t\). Portfolio value:
\[
V_t=\phi_t x_t+\psi_t.
\]

Self-financing means no external cash injection/withdrawal:
\[
dV_t=\phi_t\,dx_t,
\]
(in frictionless setting).

Integrated form:
\[
V_t=V_0+\int_0^t \phi_s\,dx_s.
\]

Replication of terminal payoff \(H(x_T)\): find \((V_0,\phi)\) such that
\[
H(x_T)=V_0+\int_0^T\phi_s\,dx_s.
\]

---

## 2.6 Black-Scholes PDE from pathwise self-financing
Assume candidate value function \(V(t,x)\in C^{1,2}\), and model gives
\[
d[x]_t=\sigma^2 x_t^2 dt.
\]
Apply pathwise Ito:
\[
dV=\partial_tV\,dt+\partial_xV\,dx+\frac12\partial_{xx}V\,d[x]_t
=\Big(\partial_tV+\frac12\sigma^2x^2\partial_{xx}V\Big)dt+\partial_xV\,dx.
\]
Self-financing replication requires \(dV=\phi\,dx\). Match coefficients:
\[
\phi=\partial_xV,\qquad \partial_tV+\frac12\sigma^2x^2\partial_{xx}V=0.
\]

(With interest rate terms included, classical BS PDE acquires \(r x V_x-rV\).)

---

## 2.7 Portfolio algorithms and growth decomposition
For asset \(i\), period return:
\[
R_t^{(i)}=\frac{X_t^{(i)}-X_{t-1}^{(i)}}{X_{t-1}^{(i)}}.
\]
Portfolio weight vector \(\theta_t\in\Delta^m\) (simplex).
Growth factor period \(t\):
\[
G_t=1+\sum_{i=1}^m \theta_t^{(i)}R_t^{(i)}.
\]
Terminal value:
\[
V_T=V_0\prod_{t=1}^T G_t,
\quad
\log V_T=\log V_0+\sum_{t=1}^T \log G_t.
\]

This log decomposition is essential for optimization, regret bounds, and Kelly approximations.

### Drawdown
Running peak \(V_t^*=\max_{s\le t}V_s\), drawdown \(D_t=V_t^*-V_t\), max drawdown
\[
\mathrm{MDD}_T=\max_{s\le T}D_s.
\]

---

## 2.8 Optimal control and HJB
Continuous-time value function (generic):
\[
V(t,x)=\sup_{a_{[t,T]}}\mathbb E_{t,x}\Big[\int_t^T q(s,X_s,a_s)\,ds+h(X_T)\Big].
\]
Suppose controlled diffusion
\[
dX_s=\mu(s,X_s,a_s)ds+\sigma(s,X_s,a_s)dW_s.
\]
Then HJB:
\[
\partial_tV+\sup_{a}\Big\{q(t,x,a)+\mu(t,x,a)\partial_xV+\frac12\sigma^2(t,x,a)\partial_{xx}V\Big\}=0,
\quad V(T,x)=h(x).
\]

This is Bellman principle in infinitesimal form.

---

## 2.9 Optimal execution (inventory liquidation)
State variables from handout: inventory \(q_t\), midprice \(x_t\), execution speed \(a_t\), execution price \(z_t\), cash \(y_t\).

Inventory dynamics for liquidation:
\[
dq_t=-a_tdt,\qquad q_T=0.
\]

Temporary impact model in handout form:
\[
z_t=x_t-\frac A2-f(a_t).
\]

Execution revenue increment roughly \(z_t a_tdt\). Ignoring drift in \(x\), objective reduces to maximizing expected liquidation proceeds minus impact costs.

For linear impact \(f(a)=\kappa a\), one obtains quadratic control penalty in HJB; optimal control becomes linear in costate gradient (or in inventory under quadratic ansatz), yielding constant-rate liquidation under simplified assumptions:
\[
a_t^*=\frac{q_t}{T-t},
\]
which gives TWAP schedule for initial problem:
\[
a_t^*=\frac{q_0}{T}.
\]

This exact conclusion appears in the handout's final optimal execution pages.

---

# 3) WORKED EXAMPLES (BASIC \(\to\) EXAM LEVEL)

## Example 1 - Dice game with one optional reroll
A fair die payoff equals shown face. Player may reroll once after seeing first outcome.

Optimal policy:
- Keep first roll if \(x\ge c\) threshold,
- Reroll otherwise.

Expected reroll value:
\[
\mathbb E[D]=\frac{1+2+3+4+5+6}{6}=3.5.
\]
Hence rational threshold is keep when \(x\ge4\), reroll for \(1,2,3\).

Fair game value:
\[
V=\frac16(3.5+3.5+3.5+4+5+6)=\frac{25.5}{6}=4.25.
\]
So fair entry fee is 4.25.

**Why this matters:** first Bellman-style stopping/continuation decision.

---

## Example 2 - Fibonacci recursion and subproblems
Naive recursion:
\[
F(n)=F(n-1)+F(n-2),
\]
recomputes same states exponentially many times.

DP fix (bottom-up):
\[
F_0=0,\ F_1=1,\ F_k=F_{k-1}+F_{k-2}.
\]
Complexity drops from \(O(\varphi^n)\) to \(O(n)\), memory \(O(1)\) with rolling update.

Interview lesson from handout: detect repeated subproblems early.

---

## Example 3 - Coin change (handout parameters)
Amount \(n=100\), coins \(\{1,2,5,10\}\). Using recurrence in Section 2.2 yields
\[
W(100,4)=2156.
\]

Check logic:
- recurrence enforces exact decomposition,
- no over-count because ordering is fixed by coin-type index.

---

## Example 4 - Pathwise Ito on geometric Brownian form
Suppose
\[
B_t=\mu t+\sigma W_t,
\quad S_t=S_0\exp\Big(B_t-\frac12\sigma^2 t\Big).
\]
Take \(f(t,b)=S_0\exp(b-\frac12\sigma^2 t)\).
Then pathwise/Ito calculus gives
\[
dS_t=S_t\,dB_t=S_t(\mu dt+\sigma dW_t).
\]
Quadratic variation:
\[
[S]_t=\int_0^t\sigma^2 S_u^2 du.
\]

---

## Example 5 - Self-financing replication identity
Given smooth \(V(t,x)\), choose \(\phi_t=\partial_xV(t,x_t)\).
Then
\[
d\Big(V_t-\int_0^t\phi_sdx_s\Big)=\Big(\partial_tV+\frac12\sigma^2x_t^2\partial_{xx}V\Big)dt.
\]
If PDE term is zero, bracket process is constant, so
\[
V_T=V_0+\int_0^T\phi_sdx_s,
\]
which is exact replication.

---

## Example 6 - Optimal liquidation with linear impact
Setup (simplified from handout):
\[
dq_t=-a_tdt,\ q_T=0,
\quad dx_t=\sigma dW_t,
\quad z_t=x_t-\kappa a_t.
\]
Objective:
\[
\max_a\ \mathbb E\int_0^T z_ta_tdt.
\]
Substitute \(z_t\):
\[
\max_a\ \mathbb E\int_0^T (x_ta_t-\kappa a_t^2)dt.
\]
HJB yields optimizer of form
\[
a_t^*=\frac{1}{2\kappa}(x_t-\partial_qV).
\]
Under standard quadratic ansatz in \(q\), \(x\)-dependence drops in expectation and policy becomes deterministic linear schedule; with terminal inventory hard constraint, solution reduces to constant speed TWAP:
\[
a_t^*=q_0/T,
\quad q_t=q_0(1-t/T).
\]

---

# 4) GUIDED PRACTICE (FROM REPO QUESTIONS)

## 4.1 Practice Set A - DP and Bellman

### Q(A1) Derive Bellman recursion from finite-horizon objective.
**Solution outline**
1. Split objective at first step.
2. Condition on first action and next state.
3. Recognize future optimal term as \(V_{t+1}\).
4. Maximize over first action.

### Q(A2) Coin-change recurrence for \(W(n,m)\).
**Solution**
Use include/exclude last coin type argument; produce
\(W(n,m)=W(n,m-1)+W(n-c_m,m)\), with boundaries in Section 2.2.

### Q(A3) Why naive Fibonacci recursion is poor in interview coding?
**Answer**
Overlapping subproblems create exponential time; use memoization/tabulation.

**Common mistakes**
- Missing base cases,
- Double-counting permutations in coin-change,
- Using recursion without caching.

**Examiner expectations**
- Clear state definition,
- Correct recurrence,
- Boundary conditions explicitly stated.

---

## 4.2 Practice Set B - Quadratic variation and pathwise integrals

### Q(B1) Define finite quadratic variation along partitions.
Need all elements:
- partition sequence,
- squared increment sum,
- pointwise/uniform convergence to continuous \([x]_t\).

### Q(B2) Explain why BV assumptions fail for realistic high-frequency prices.
Roughness at micro time scales; variation blows up while quadratic variation remains finite and informative.

### Q(B3) Derive integration-by-parts identity when \(x\in D\), \(y\in BV\).
\[
\int x\,dy=x_ty_t-x_0y_0-\int y\,dx.
\]
(plus jump terms in cadlag generality where applicable).

**Common mistakes**
- Confusing total variation with quadratic variation,
- Forgetting partition dependence in definitions,
- Dropping regularity assumptions in Ito expansion.

---

## 4.3 Practice Set C - Continuous-time trading and PDEs

### Q(C1) What is self-financing? Give differential and integral forms.
Differential: \(dV_t=\phi_tdx_t\). Integral: \(V_t=V_0+\int_0^t\phi_sdx_s\).

### Q(C2) Derive Black-Scholes-type PDE in frictionless, zero-rate setup.
Use Ito + matching with self-financing; final PDE:
\[
\partial_tV+\frac12\sigma^2x^2\partial_{xx}V=0.
\]

### Q(C3) Explain economic meaning of \(\phi_t=V_x\).
It is hedge ratio (local sensitivity of portfolio value to underlying price).

**Common mistakes**
- Sign errors when matching \(dt\) and \(dx\) terms,
- Writing BS PDE without stating modelling assumptions,
- Treating \(x_t\) as BV when using Ito terms.

---

## 4.4 Practice Set D - Optimal execution from handout

### Q(D1) Setup liquidation control problem from primitives.
State: \((x_t,q_t,y_t)\). Control: \(a_t\). Constraint: \(q_T=0\).

### Q(D2) Derive PnL with temporary impact.
\[
\text{PnL}_{t,T}=\int_t^T\big(x_s-A/2-f(a_s)\big)a_sds.
\]

### Q(D3) Derive HJB and first-order condition for optimal \(a\).
If Hamiltonian includes \(-\kappa a^2-aV_q\), FOC gives
\[
a^*=\frac{-V_q}{2\kappa}
\]
(up to sign convention for \(q\)-dynamics).

### Q(D4) Show TWAP for linear-impact, no-drift benchmark.
Solve resulting Riccati/ODE under terminal inventory constraint; get constant speed.

### Q(D5) Market making conceptual extension.
Control is bid/ask quote placement + sizes, objective balances spread capture vs inventory risk + adverse selection.

**Examiner expectations**
- Correct state/control specification,
- Correct sign in inventory ODE,
- Boundary condition at \(T\),
- Interpretation of policy, not only formula.

---

# 5) ADVANCED INSIGHTS

## 5.1 Intuition hacks
1. **Bellman = local-to-global optimality glue.**
2. **Quadratic variation = roughness currency** for finance paths.
3. **Self-financing = accounting identity + admissibility constraint**.
4. **HJB = Bellman at infinitesimal horizon**.
5. **Execution control = inventory-risk-speed trade-off**.

## 5.2 Cross-topic connections
- DP (discrete) \(\leftrightarrow\) HJB (continuous).
- Pathwise Ito \(\to\) pricing PDE \(\to\) hedging policy.
- Portfolio growth decomposition \(\to\) drawdown risk constraints.
- Optimal execution and market making are both stochastic control under microstructure frictions.

## 5.3 Interview-level understanding
Be able to explain, quickly and clearly:
- Why naive recursion fails and DP fixes it.
- Why standard Riemann calculus is insufficient for rough price paths.
- Why \(V_x\) is hedge ratio.
- Why constant-speed liquidation can be optimal in linear-impact benchmark.
- Which assumptions break first in real markets (nonlinear impact, drift, alpha decay, queue priority, latency).

---

# 6) EXAM STRATEGY

## 6.1 Topic ranking (highest to lower expected payoff)
1. **DP/Bellman/HJB derivation pipeline**
2. **Self-financing + Black-Scholes PDE derivation**
3. **Quadratic variation and pathwise Ito formula**
4. **Optimal execution setup and TWAP benchmark**
5. **Portfolio growth, rebalancing, drawdown**
6. **Market making conceptual framework**

## 6.2 Typical question patterns
- "State and prove/derive" (Bellman recursion, HJB skeleton, PDE from Ito).
- "Interpretation" (economic meaning of terms/controls).
- "Compute under simplified assumptions" (constant allocation, linear impact).
- "Critique assumptions" (where model realism breaks).

## 6.3 Time allocation blueprint (per 100-mark paper)
- 10%: scan and ranking by confidence.
- 60%: high-confidence derivation-heavy questions first.
- 20%: medium questions with partial-credit structure.
- 10%: final pass for notation, sign checks, boundary conditions.

## 6.4 High-frequency mistakes to avoid
- Missing terminal/boundary conditions.
- Sign mistakes in inventory dynamics.
- Writing formulas without assumptions.
- Ignoring admissibility constraints on controls.
- Conflating expected PnL and almost-sure pathwise identities.

---

# 7) SUMMARY SHEETS

## 7.1 Formula sheet

### Bellman / DP
\[
V_t(x)=\sup_a\{r_t(x,a)+\mathbb E[V_{t+1}(X_{t+1})|X_t=x,a]\},\quad V_T=g.
\]

### Continuous-time HJB
\[
\partial_tV+\sup_a\{q+\mu V_x+\tfrac12\sigma^2V_{xx}\}=0,\quad V(T,x)=h(x).
\]

### Quadratic variation
\[
[x]_t=\lim_{n\to\infty}\sum_{t_i^n\le t}(\Delta x_i)^2.
\]

### Pathwise Ito/Follmer
\[
f(x_t)-f(x_0)=\int_0^t f'(x_{s-})dx_s+\frac12\int_0^t f''(x_{s-})d[x]_s.
\]

### Self-financing
\[
dV_t=\phi_tdx_t,
\quad
V_t=V_0+\int_0^t\phi_sdx_s.
\]

### Zero-rate Black-Scholes PDE form
\[
\partial_tV+\frac12\sigma^2x^2V_{xx}=0,
\quad
\phi=V_x.
\]

### Drawdown
\[
V_t^*=\max_{s\le t}V_s,
\quad
D_t=V_t^*-V_t,
\quad
\mathrm{MDD}_T=\max_{t\le T}D_t.
\]

### Execution benchmark
\[
dq_t=-a_tdt,
\quad
z_t=x_t-A/2-f(a_t),
\quad
a_t^{\text{TWAP}}=q_0/T\ \text{(linear-impact benchmark)}.
\]

## 7.2 Ultra-quick revision notes
- Bellman principle is the backbone of both DP and HJB.
- Quadratic variation enables stochastic/pathwise calculus on rough price paths.
- Self-financing is the accounting law behind replication.
- HJB gives optimal control; boundary conditions determine uniqueness.
- In execution, the core trade-off is impact cost now vs risk of waiting.

## 7.3 Last-24-hours checklist
- Can you derive Bellman and HJB from first principles?
- Can you derive BS PDE from Ito + self-financing?
- Can you define QV and explain why it matters in finance?
- Can you set up and solve linear-impact liquidation to TWAP?
- Can you state all assumptions before using formulas?

---

## Final note
This master file is designed to be self-contained and exam-focused. Use it with the roadmap and the Bayesian/statistical master files to build full-stack quant reasoning from probability foundations to market microstructure control.

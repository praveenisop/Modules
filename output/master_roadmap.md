# Master Roadmap - High-Performance Exam Preparation Plan

> Scope: Algorithmic Trading & HFT + Bayesian Inference + Foundations of Statistical Inference
> Goal: top-rank exam performance with mathematically rigorous understanding and exam-speed execution.

---

## 0) How to use this plan

- Each day has four blocks:
  1. **Theory build** (new concepts)
  2. **Derivation drill** (write proofs/derivations from memory)
  3. **Problem practice** (repo exercises/solutions)
  4. **Recall & review** (active retrieval + error log)
- Keep one notebook called **Mistake Bank**:
  - Concept mistake
  - Algebra mistake
  - Interpretation mistake
  - Time-management mistake
- Every 3rd day: mini-mock (timed) + post-mortem.

---

## 1) Priority order (exam-first)

If your exam order differs, reorder blocks accordingly. Baseline priority from technical dependency:
1. Foundations of Statistical Inference (FSI) - prerequisite math language
2. Bayesian Inference and Computation (BIC) - builds on probability/inference
3. Algorithmic Trading & HFT (AHFT) - combines stochastic calculus + control + microstructure

---

## 2) 35-Day Day-by-Day Plan (Intensive but realistic)

## Phase I - Core Foundations (Days 1-10)

### Day 1 (FSI)
- Theory: probability spaces, sigma-algebras, measure basics, conditional probability.
- Derivations: union/intersection identities, conditional manipulations.
- Practice: Week1 exercise + solution cross-check.
- Review: 30-min formula recall.

### Day 2 (FSI)
- Theory: random variables, measurability, distributions, expectation.
- Derivations: \(E[g(X)]\) forms (discrete/continuous).
- Practice: Week2 exercises 2.1-2.5.
- Review: concept map (RV \(\to\) distribution \(\to\) expectation).

### Day 3 (FSI)
- Theory: moments, MGFs, standard distributions.
- Derivations: MGF-based mean/variance extraction.
- Practice: Week3 exercises.
- Mini-mock 1 (45-60 min): closed-notes fundamentals.

### Day 4 (FSI)
- Theory: multivariate distributions, covariance, MVN basics.
- Derivations: linear transform of Gaussian vectors.
- Practice: Week3/4 relevant multivariate items.
- Review: error log update.

### Day 5 (FSI)
- Theory: convergence concepts, LLN.
- Derivations: convergence mode definitions and implications.
- Practice: Week4 exercises (including Monte Carlo component).
- Review: 20-question rapid oral self-test.

### Day 6 (FSI)
- Theory: CLT and convergence in distribution.
- Derivations: standardization and asymptotic statements.
- Practice: Week5 exercises.
- Mini-mock 2: LLN/CLT + basic CI questions.

### Day 7 (FSI)
- Theory: point estimation, CI framework.
- Derivations: asymptotic CI construction template.
- Practice: Week8 exercise sections 1-2.
- Review: formula card creation.

### Day 8 (FSI)
- Theory: MLE definitions + examples.
- Derivations: full MLE from likelihood/log-likelihood/second derivative checks.
- Practice: Week9 exercises and compare with solutions.
- Review: mistake bank cleanup.

### Day 9 (FSI)
- Theory: Fisher information, asymptotic normality, delta method.
- Derivations: compute \(I(\theta)\), apply delta method.
- Practice: Week10 exercise/solution.
- Mini-mock 3: MLE + Fisher + CI.

### Day 10 (FSI)
- Theory: hypothesis testing, NP lemma, LRT/GLRT.
- Derivations: test statistic and rejection region design.
- Practice: Week11 exercises + solutions.
- Review: FSI summary consolidation.

---

## Phase II - Bayesian Core Mastery (Days 11-23)

### Day 11 (BIC)
- Theory: Bayesian vs frequentist paradigm, Bayes theorem mechanics.
- Derivations: posterior from priorxlikelihood and normalization logic.
- Practice: `problems1 (1)`.
- Review: create Bayesian notation sheet.

### Day 12 (BIC)
- Theory: exchangeability and de Finetti intuition.
- Derivations: conditional probability and independence manipulations.
- Practice: Chapter 1/lecture slides recap questions.
- Review: 15-minute whiteboard explanation drill.

### Day 13 (BIC)
- Theory: Binomial-Beta conjugacy and posterior summaries.
- Derivations: full algebra + MAP + credible interval forms.
- Practice: `problems2_week2` Q1 + `solutions2_week2`.
- Mini-mock 4: conjugate posterior derivations.

### Day 14 (BIC)
- Theory: Exponential-Gamma conjugacy.
- Derivations: posterior + posterior predictive.
- Practice: `week4&5` problems 1-2 and solutions.
- Review: compare CI vs credible interval interpretations.

### Day 15 (BIC)
- Theory: Normal model conjugacy and prior sensitivity.
- Derivations: complete-the-square derivation.
- Practice: slide-based worked examples.
- Review: concept flashcards.

### Day 16 (BIC)
- Theory: posterior predictive distributions.
- Derivations: integral form and closed-form in conjugate cases.
- Practice: predictive questions in week4&5 + 4bics-1 material.
- Mini-mock 5: posterior predictive + interpretation.

### Day 17 (BIC)
- Theory: non-informative priors, Jeffreys prior, invariance.
- Derivations: change-of-variable and Fisher info route.
- Practice: non-informative exercises from week4&5 and slides.
- Review: sensitivity checklist.

### Day 18 (BIC)
- Theory: inverse transform and rejection sampling.
- Derivations: CDF inversion + acceptance probability.
- Practice: `problems4_week3` + `solutions4_week3`.
- Review: write pseudocode from memory.

### Day 19 (BIC)
- Theory: Markov chains, stationarity, ergodicity.
- Derivations: detailed balance intuition and stationary checks.
- Practice: `problems5_week7`.
- Mini-mock 6: MC fundamentals + sampling methods.

### Day 20 (BIC)
- Theory: Metropolis-Hastings.
- Derivations: acceptance ratio general and symmetric cases.
- Practice: `problems5_week8` Q1-Q2 and solutions.
- Review: tuning notes (step size/acceptance trade-off).

### Day 21 (BIC)
- Theory: Gibbs and Metropolis-within-Gibbs.
- Derivations: full conditionals and Gibbs as MH special case.
- Practice: `problems5_week9` + solutions.
- Review: MCMC diagnostics checklist.

### Day 22 (BIC)
- Theory: data augmentation and missing data.
- Derivations: observed vs complete likelihood; conditional steps.
- Practice: `problems6_week10` + `solutions_week10`.
- Mini-mock 7: design full MCMC for latent-variable model.

### Day 23 (BIC)
- Theory: Gaussian processes + ABC overview.
- Derivations: covariance-function properties.
- Practice: `problems6_week11`.
- Review: Bayesian module formula sheet finalization.

---

## Phase III - Algorithmic Trading & HFT Mastery (Days 24-30)

### Day 24 (AHFT)
- Theory: module overview, motivation, quant interview skill requirements.
- Derivations: Bellman principle from first principles.
- Practice: DP examples (Fibonacci, coin change).
- Review: code recurrence templates.

### Day 25 (AHFT)
- Theory: quadratic variation and pathwise setup.
- Derivations: partition-based QV definitions and identities.
- Practice: prove/interpret QV properties from notes.
- Mini-mock 8: definitions + theorem statements.

### Day 26 (AHFT)
- Theory: pathwise calculus and Follmer integral.
- Derivations: second-order expansion leading to Ito-type formula.
- Practice: short proof reconstruction drills.
- Review: notation cleaning.

### Day 27 (AHFT)
- Theory: self-financing and continuous-time PnL.
- Derivations: replication and Black-Scholes PDE skeleton.
- Practice: derive \(\phi=V_x\), PDE coefficient matching.
- Mini-mock 9: full derivation timed.

### Day 28 (AHFT)
- Theory: portfolio algorithms, rebalancing, transaction costs, drawdown.
- Derivations: log-growth decomposition.
- Practice: constant-allocation and drawdown calculations.
- Review: risk metrics quick sheet.

### Day 29 (AHFT)
- Theory: optimal control and HJB.
- Derivations: Bellman-to-HJB limit argument.
- Practice: simplified control examples and boundary conditions.
- Review: common sign mistakes list.

### Day 30 (AHFT)
- Theory: microstructure + optimal execution + TWAP benchmark + market making overview.
- Derivations: liquidation HJB under linear impact.
- Practice: compute optimal speed and interpret economics.
- Mini-mock 10: full AHFT long-form question.

---

## Phase IV - Integration + Mock Exams (Days 31-35)

### Day 31
- Mixed mock paper A (FSI-heavy) timed.
- Detailed post-mortem and rewrite of weak derivations.

### Day 32
- Mixed mock paper B (BIC-heavy) timed.
- Focus on posterior and MCMC question speed.

### Day 33
- Mixed mock paper C (AHFT-heavy) timed.
- Focus on control/PDE derivation clarity.

### Day 34
- Targeted repair day:
  - weakest 3 topics,
  - 2 derivations each from memory,
  - 20 short conceptual checks.

### Day 35
- Final full simulation (all modules integrated if format allows).
- Evening: light formula revision only, no heavy new content.

---

## 3) Daily time template (recommended)

Use this as a high-performance but sustainable default:
- 90 min theory build
- 90 min derivation drill
- 90 min problem solving (timed)
- 45 min solution comparison and error coding
- 30 min recall (no notes)

Total focused time: ~6 hours.

If your schedule is tighter, cut proportionally but preserve **daily retrieval** and **timed practice**.

---

## 4) Weekly structure add-ons

- **1 rest/light day per 7 days** (only 60-90 min light recall).
- **2 mini-mocks per week minimum**.
- **End-of-week synthesis note**:
  - 1-page formula summary,
  - 1-page mistakes summary,
  - 1-page "exam heuristics" summary.

---

## 5) Performance rules for top-rank output

1. Never read passively: always derive/write/solve.
2. Convert every mistake into a reusable rule.
3. For every formula, know:
   - assumptions,
   - derivation route,
   - failure mode.
4. Practice full solutions with exposition quality (examiner-readable).
5. Track speed explicitly (minutes per question type).

---

## 6) Mock-test blueprint

For each mock:
- Simulate real constraints (timer, no interruptions).
- Mark by rubric:
  - mathematical correctness,
  - completeness of derivation,
  - interpretation quality,
  - time discipline.
- Post-mortem categories:
  - concept gap,
  - algebra slip,
  - notation sloppiness,
  - strategic time error.

---

## 7) Final week micro-checklist

- [ ] Can derive Bayes theorem and all key conjugate posteriors quickly.
- [ ] Can derive MLE asymptotics + delta method CI without notes.
- [ ] Can derive Bellman recursion and HJB skeleton from first principles.
- [ ] Can explain QV/pathwise Ito and self-financing link to pricing.
- [ ] Can design MH/Gibbs sampler and explain diagnostics.
- [ ] Can write complete solutions with clean logic and notation under time pressure.

---

## 8) Adapting by exam order

If your exam order is known:
- Move the nearest exam module to current day block,
- Keep 30% daily maintenance for the other modules,
- Last 5 days before each exam: 70% that module, 30% mixed retention.

---

## 9) Output integration guide

Use these files in tandem:
- `algorithmic_trading_master.md`
- `bayesian_inference_master.md`
- `statistical_inference_master.md`

Workflow each day:
1. Read selected section from master note,
2. Rewrite derivations from memory,
3. Attempt repository questions,
4. Validate against solutions,
5. Log and fix errors.

This loop is designed for gold-medal exam performance: deep understanding + speed + reliability under pressure.

# Does Learning with AI Help or Hurt Skills Once the AI Is Gone?

Research design project for ECON 523 (Causal Inference & Policy Evaluation), University of Illinois Urbana-Champaign, Fall 2026. Team of two: Wulan Bao and Jingwei Yu.

> **Note:** This is a *proposed* study planned for Fall 2027. All estimates come from simulated data that the course generated from our design. No real students were involved.

## Question

AI tools can explain code and errors, but giving complete solutions may reduce practice. Does access to an AI assistant while learning data analysis change what students can do **without** AI afterwards?

## Design

- **Participants:** 300 master's students in 30 classroom cohorts, plus 15 comparison students with no AI access.
- **Within-student randomization:** each student learns two modules, one with an AI chat window and one without. Which module gets AI is randomized within cohort and pretest pairs, so each student is compared with themselves.
- **Outcomes:** unaided tests at week 6 and a retention test at week 14.

## Analysis

- **Main estimand (ITT):** regression of standardized scores on AI access, with student fixed effects, cohort × module fixed effects and the module pretest; standard errors clustered by cohort.
- **Secondary estimand (2SLS):** effect per 10 minutes of actual AI use, instrumenting use with access.
- **Assumption checks:** balance, attrition, spillovers between modules, first-stage strength.
- **Robustness:** randomization inference (1,000 reshuffles), alternative specifications, IPW and worst/best-case bounds for missing scores, effects by test part.
- **Simulation:** re-ran the estimators on 100 re-randomized draws to check bias, standard errors and confidence-interval coverage, and simulated changes to the data-generating process.

## Main results (simulated data)

| | Week 6 | Week 14 |
|---|---|---|
| ITT effect (SD) | **0.381** [0.26, 0.51] | **0.179** [0.07, 0.29] |
| Coding part (SD) | 0.578 | 0.309 |
| 2SLS, per 10 min of AI use (SD) | 0.046 | 0.021 |

- A gain of 0.381 SD is about 5.4 points on a 100-point test. It comes almost entirely from coding; effects on concepts and interpretation are small and not significant.
- First stage: access raised AI use by about 83 minutes (F = 1,159).
- About 1 in 5 students used AI for their non-AI module, so spillovers are the main threat.
- Students who mostly asked for complete solutions scored 1.13 SD lower (descriptive, not causal).
- In 100 simulated draws the estimators showed no bias, and 95% intervals covered the truth 95–96% of the time.

## My role

I proposed the research question, which the team selected, led most of the study design, and wrote most of the R analysis and simulation code. Jingwei Yu and I presented the project together.

## Files

| Path | What it is |
|---|---|
| `code/analysis_and_simulation.Rmd` | R: main estimates, assumption checks, robustness, bias/variance simulation |
| `slides/final_presentation.pdf` | Final presentation |
| `slides/appendix_tables_figures.pdf` | Appendix tables and figures |

The simulated data and the instructor's simulation functions (`simulate.R`) belong to the course and are not included, so the code will not run as is.

**Tools:** R (fixest, randomization inference, Monte Carlo simulation)

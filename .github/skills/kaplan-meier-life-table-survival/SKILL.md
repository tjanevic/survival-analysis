---
name: kaplan-meier-life-table-survival
description: Use when estimating survival or time-to-event outcomes from cohort data where follow-up times are unequal or censoring is present.
---

## Overview

When people are followed for different lengths of time, or some leave before the outcome occurs, you can't use simple proportion methods. Survival analysis handles this by working with the sequence of events rather than demanding equal observation periods.

Two non-parametric approaches: life table and Kaplan-Meier. Neither assumes a specific shape for the underlying survival distribution. Both estimate the survival probability over time.

**Censoring**: a subject is censored when their outcome status becomes unknown after a certain point. Loss to follow-up, end of study before endpoint reached. Censoring is distinct from competing risk. Death is a competing risk (the person can no longer develop most outcomes), not censoring.

## When to Use

Use when:
- Follow-up times differ across participants
- Some participants are censored before the study ends
- You need cumulative survival probability or median survival time
- You want to compare two groups' survival experience visually or statistically

**Kaplan-Meier vs. life table**: Both produce equivalent estimates at large N. The choice is about presentation and what interval structure fits your data. Kaplan-Meier ties estimates to actual event times, so it's the standard in software and publications. Life table groups time into fixed intervals. The grouping choice matters: narrower intervals reduce bias but increase visual noise; wider intervals make the summary cleaner but introduce midpoint censoring assumptions that can distort results if intervals are too broad. Life table was designed for hand calculation in an era before software. That historical ease is obsolete. Today, use Kaplan-Meier unless you have a specific reason to group (like summarizing hundreds of events for a table).

## Core Pattern

Both methods compute a **conditional probability of surviving each interval**, then multiply across intervals for **cumulative survival**.

```
S(t) = P(survive interval 1) × P(survive interval 2 | survived 1) × ...
```

Key quantities at each time point:
- `ni` = number at risk at start of interval
- `di` = number of events during interval
- `qi = di / ni` = conditional probability of event
- `pi = 1 - qi` = conditional probability of survival
- `Si = pi × Si-1` = cumulative survival

## Step-by-Step Process

**Kaplan-Meier:**
1. Sort all event times from smallest to largest.
2. At each event time, count who is at risk (`ni`), who had the event (`di`), and who was censored just before (subtract from `ni`).
3. Compute `qi = di/ni`, then `pi = 1 - qi`.
4. Cumulative survival: `Si = Si-1 × pi`. Starts at 1.0.
5. Plot as a step function. Mark censored individuals on the curve.
6. Cumulative incidence at any time = `1 - S(t)`.

**Life Table:**
1. Define fixed intervals (e.g., yearly).
2. For each interval, record entries, deaths, and censored.
3. Adjust denominator for censoring: `n_adj = n - c/2` (assume censoring occurs midway).
4. Conditional probability of survival: `(n_adj - d) / n_adj`.
5. Multiply across intervals for cumulative survival.

## Judgment & Heuristics

Kaplan-Meier uses actual event times as cutpoints. Life table uses fixed intervals you choose ahead of time.

Life table interval width is the real tradeoff. Narrower intervals reduce bias from the midpoint censoring assumption but can create a jagged, hard-to-read summary. Wider intervals make the summary cleaner but introduce more bias if censoring is lumpy within the interval. At large N with many events per interval, this bias shrinks.

Censoring must be non-informative (independent of the outcome). If people drop out because they're getting sicker, the censoring is informative and your survival estimates are biased. This is one of the core assumptions you cannot test from the data alone.

When survival curves cross, the log-rank test is not the right comparison tool. The log-rank test is most sensitive to differences late in follow-up. Wilcoxon weights earlier differences more. Choose based on your hypothesis.

Estimating without accounting for censoring assumes everyone is at risk for the full period. This overestimates the denominator and underestimates risk. The degree of bias depends on how many are censored and when.

## Common Mistakes

- Treating censored observations as non-events rather than removing them from the risk set appropriately.
- Using simple risk proportion when there's censoring. Even small amounts of censoring bias the estimate.
- Comparing median survival times without showing the full curve. Medians can look similar even when curves diverge substantially.
- Treating competing risks as censoring. If a participant dies from another cause, they are not censored for cardiovascular disease outcomes.
- Ignoring the assumption of non-informative censoring. Loss to follow-up correlated with disease severity invalidates the survival estimate.

## Quick Reference

| Feature | Kaplan-Meier | Life Table |
|---|---|---|
| Cutpoints | Actual event times | Fixed intervals (chosen by analyst) |
| Best for | Standard choice; ties to real event times | Summarizing many events into a cleaner table |
| Bias from interval choice | None | Wider intervals = more bias from midpoint assumption |
| Variance | Higher with small N | Lower with wide intervals |
| Censoring adjustment | Remove from risk set at event time | Subtract c/2 from denominator |
| Outputs | Survival curve, median survival, cumulative incidence | Same |
| Comparison test | Log-rank (late differences), Wilcoxon (early differences) | Same |
| Can estimate hazard ratio? | No, need Cox model | No, need Cox model |
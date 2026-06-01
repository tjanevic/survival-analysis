---
name: cohort-study-design
description: Use when designing a cohort study, evaluating whether a cohort design is appropriate for a research question, or explaining the features and tradeoffs of cohort studies compared to other designs.
---

## Overview

A cohort is a group of people who share a common experience or condition. A cohort study measures, and often compares, the incidence of disease across one or more cohorts over time. The defining move: you start with people at risk and follow them forward.

Cohorts can be defined by health system, occupation, residence, or almost any shared characteristic. What matters is that individuals included at baseline are actually at risk for the outcome.

## When to Use

Use a cohort design when you need to:
- Establish temporality (exposure before outcome)
- Estimate incidence directly
- Study multiple outcomes from a single exposure
- Examine time-varying exposures or covariates
- Reduce recall bias (compared to case-control)

Not ideal when outcomes are rare or when follow-up over long periods is logistically impossible.

## Core Pattern

Two groups (exposed, unexposed) followed over time to compare outcome occurrence.

```
Exposed   → Outcome / No Outcome
Unexposed → Outcome / No Outcome
         TIME →
```

Closed cohort: fixed membership, no entry after baseline. Can estimate risks and rates.
Open/dynamic cohort: membership changes over time. Should estimate rates, not risks.

## Step-by-Step Process

1. Define the cohort and eligibility criteria. Everyone at baseline must be at risk for the outcome.
2. Measure exposure at baseline (or track it over time if time-varying).
3. Follow participants forward. Record when outcomes occur.
4. Account for censoring, loss to follow-up, and competing events.
5. Choose your measure of association: risk ratio (closed cohort, no censoring) or rate ratio (open cohort or with censoring).

## Judgment & Heuristics

Selection bias in cohorts operates at two points: entry and retention. The dominant concern in most cohort studies is loss to follow-up. Unlike case-control studies where selection happens after outcomes are known, in a cohort it's about who stays in during follow-up. Differential loss (related to both exposure and outcome) biases your estimates.

But entry-point selection bias exists too. Whenever cohort membership is conditioned on something related to both exposure and outcome, you can get baseline imbalance. Occupational cohorts are the classic example: enrollment requires being employed, which correlates with health status and exposure level (the healthy worker effect). This isn't automatically fatal. Just recognize it's happening and think about whether the bias direction matters for your question.

Information bias in cohorts shows up as detection or observer bias, not recall bias. The exposure is usually measured prospectively, so participants aren't reconstructing history.

Person-time is the denominator for rates. Only count time when someone is actually at risk. Don't count time after the person develops the outcome, dies, or is otherwise no longer at risk. Don't count if immune or lacks the target organ.

If you have competing risks or censoring, use rates and survival analysis. Pure count methods (simple risk proportions) assume everyone is observed for the same period. They're biased when that's not true.

## Common Mistakes

- Including people at baseline who are not at risk (already have the outcome, already immune).
- Ignoring entry-point selection bias. If your cohort is defined by a condition that correlates with exposure and outcome, name it and assess the direction.
- Treating loss to follow-up as ignorable. If sicker people drop out, you underestimate event rates.
- Using risk proportions when there's censoring or unequal follow-up times.
- Conflating censoring with competing risk. Death is a competing risk (the person is truly no longer at risk), not censoring.
- Counting person-time during induction periods where exposure couldn't have contributed to disease.

## Quick Reference

| Feature | Closed Cohort | Open/Dynamic Cohort |
|---|---|---|
| Membership | Fixed at baseline | Can enter/leave |
| Follow-up | Equal | Unequal |
| Primary measure | Risk or rate | Rate |
| Method | Pure count or survival | Survival / person-time |
| Main bias concern | Loss to follow-up | Loss to follow-up, entry timing |
| Selection bias type | Who stays in, who enters | Who stays in, who enters |
| Information bias type | Detection/observer | Detection/observer |
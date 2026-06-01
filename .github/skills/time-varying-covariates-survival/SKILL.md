---
name: time-varying-covariates-survival
description: Use when exposures, confounders, or effect modifiers change over follow-up time in a cohort study and you need to correctly incorporate that change into a survival analysis.
---

## Overview

Most covariates measured in cohort studies change over time. Smoking status, blood pressure, hypertension diagnosis, BMI. Treating them as fixed baseline values misclassifies exposure for everyone who changes status during follow-up.

Time-varying covariates allow the model to use the covariate's value during each interval of a participant's follow-up, not just its value at enrollment.

## When to Use

Use time-varying covariates when:
- Exposure level or status changes meaningfully over the study period
- A confounder changes over time (e.g., hypertension, drug use, pregnancy status)
- You have repeated measurements of key variables
- The research question is about the effect of current (or recent) exposure on imminent event risk

For exposures that are stable (blood type, place of birth, a single radiation event), fixed covariates are appropriate.

## Core Pattern

The Cox model with time-varying covariates:

```
λ(t|x(t)) = λ₀(t) × exp(β × x(t))
```

`x(t)` is the covariate value at time `t`, not at baseline. The model uses whatever value is current when evaluating risk.

Implementation requires restructuring the dataset. One row per person becomes multiple rows per person, one for each interval between measurement updates:

```
ID | start | stop | event | covariate_value
01 |  0    |  365 |   0   |  0  (not hypertensive year 1)
01 |  365  |  730 |   1   |  1  (became hypertensive year 2)
```

## Step-by-Step Process

1. Map out what you know about when covariate values change. How often were measurements taken?
2. Create a time-split dataset. For each interval between measurement times, assign the covariate value measured at the start of that interval. This value carries forward until the next measurement updates it (last observation carried forward, or LOCF).
3. For each person, the final record ends at either the event time or censoring, with the appropriate event indicator.
4. Fit the Cox model as usual. The software handles the rest.
5. Compare results to the model with covariate treated as fixed. If estimates differ substantially, the time-varying version is more appropriate.

## Important: LOCF and Measurement Frequency

The standard approach uses last observation carried forward. The value measured at the start of an interval is assigned for the entire interval until the next measurement arrives. You only know a new value when you observe it at the next clinic visit.

LOCF introduces measurement error, especially when intervals are long or the covariate fluctuates between visits. For a slowly changing variable like BMI, it's usually defensible. For a rapidly fluctuating one like blood pressure, it can seriously misclassify exposure status mid-interval.

Measurement frequency is a real constraint. If you measure a covariate every 3 years, you can't capture daily or weekly variation, and your time-varying estimates reflect only that coarser resolution. Be honest about this limit when interpreting results.

## Judgment & Heuristics

Different exposure types call for different analytic approaches:

- **Single fixed event** (atomic bomb radiation): fixed covariate, possibly with a latency/induction period.
- **Status that changes** (smoking, hypertension): time-varying covariate using current status.
- **Rate that varies** (uranium miner exposure): cumulative exposure variable updated at each time point.
- **Constant characteristic** (blood type): always fixed.

The measurement approach needs to match the hypothesis. If you hypothesize that current blood pressure drives current heart attack risk, you want current blood pressure in the model. If you hypothesize that early-life exposure drives adult risk, a fixed early measurement may be correct.

Confounders can also be time-varying. If a confounder changes over time and you only adjust for its baseline value, you have residual confounding. The DAG applies at each time point.

Some covariates are both confounders and mediators at different time points. This creates a methodological problem (time-varying confounding with mediation) that standard Cox models can't fully address. Methods like marginal structural models exist for this. Know when you've hit the limit of standard approaches.

## Common Mistakes

- Using baseline value for a covariate that changes substantially over follow-up. This misclassifies exposure for much of the at-risk time.
- Not considering the timing of covariate measurement relative to the event. A covariate measured after a disease onset can't confound the exposure-disease relationship.
- Confusing time-varying confounders with mediators. Adjusting for a mediator biases your exposure effect estimate.
- Assuming measurements taken every 3 years accurately represent daily or weekly exposure variation. Measurement frequency is a real constraint on how well time-varying covariates can be modeled.
- Ignoring induction/latency. If there's a biologically plausible lag between exposure and effect, don't count the exposure during that lag period.
- Applying LOCF without acknowledging the measurement error it introduces, especially for covariates that change rapidly between visits.

## Quick Reference

| Exposure Type | Analytic Approach | Example |
|---|---|---|
| Single fixed event | Fixed covariate, consider induction | Radiation exposure |
| Status changes over time | Time-varying covariate | Smoking, hypertension |
| Rate varies over time | Cumulative exposure metric | Mining exposure |
| Constant characteristic | Always fixed | Blood type, genotype |
| Time-varying confounder | Time-varying adjustment | BMI, medication use |
| Confounder + mediator | Marginal structural model | CD4 count in HIV |
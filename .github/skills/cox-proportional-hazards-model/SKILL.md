---
name: cox-proportional-hazards-model
description: Use when modeling time-to-event outcomes with multiple covariates, adjusting for confounders, or estimating hazard ratios from cohort data with censoring.
---

## Overview

The Cox proportional hazards model estimates how covariates modify the hazard of an event over time. It's semi-parametric: the baseline hazard is left unspecified, but the effect of covariates is modeled parametrically.

```
λ(t|X) = λ₀(t) × exp(β₁X₁ + β₂X₂ + ... + βₚXₚ)
```

`λ₀(t)` is the baseline hazard. You never estimate it directly. `exp(β)` is the hazard ratio.

Why "proportional"? The ratio of hazard functions for any two covariate patterns is constant across time. The baseline hazard cancels out:

```
λ(t|x₁) / λ(t|x₀) = exp(β(x₁ - x₀))
```

This is the whole justification for the model. If the ratio isn't constant, the assumption is violated.

## When to Use

Use Cox when:
- You have time-to-event data with censoring
- You need to adjust for multiple confounders
- You want hazard ratios rather than just survival curves
- You don't want to assume a particular distributional form for the baseline hazard
- Exposure or covariates vary over time (time-varying covariates)

Not appropriate when the proportional hazards assumption is clearly violated and there's no reasonable fix.

## Core Pattern

**Partial likelihood**: Cox estimates β without estimating the baseline hazard. It compares the covariates of whoever experienced the event at each event time to all cohort members at risk at that moment. Why did this person fail and not the others?

This means:
- No intercept (the intercept would correspond to the log baseline hazard)
- You can estimate ratios, not absolute rates
- Multiplicative model only, no additive form by default

## Step-by-Step Process

1. Start with a DAG. Identify confounders and potential effect modifiers before touching data.
2. Plot Kaplan-Meier curves for the main exposure. This gives you visual understanding before modeling.
3. Check functional form of continuous covariates. Plot hazard ratios across quantile categories. If roughly monotonic, linear in log-hazard is usually fine.
4. Fit crude model (exposure only).
5. Add confounders informed by the DAG.
6. Test for effect modification with cross-product terms. Report whether interaction is on multiplicative or additive scale.
7. Compare nested models using -2 log (partial) likelihood. Chi-square distribution, df = difference in parameters. Keep sample sizes identical across models you're comparing.
8. Assess proportionality assumption (see below).

## Judgment & Heuristics

**Hazard ratios are non-collapsible.** Unlike risk ratios, hazard ratios don't simply average over strata even with no confounding. An unadjusted hazard ratio won't equal a weighted average of stratum-specific hazard ratios. This breaks the usual change-in-estimate approach to confounder selection.

**Confounder selection in Cox models.** The decision rule: if a variable is plausibly on neither the causal pathway nor a collider, include it. Change-in-estimate is then diagnostic for whether it mattered empirically, not the criterion for inclusion itself.

In practice, DAG uncertainty is inevitable. Treat it as a sensitivity analysis problem. Fit models under two or three defensible DAG structures and report whether conclusions are stable across them. This is more honest than pretending one DAG is correct. Over-adjustment (including variables that don't confound) is usually less damaging than residual confounding in etiologic work.

**Proportionality is something to explore, not just assume.** Three ways to check:
1. Log-log survival plot: plot `log(-log(S(t)))` against `log(t)`. Parallel lines = proportional hazards.
2. Time-interaction term: add `X × log(t)` to the model. A significant coefficient says the hazard ratio changes over time.
3. Schoenfeld residuals: plot against time. A slope suggests non-proportionality.

**Time-varying covariates** change the model structure. Instead of a single covariate value per person, you create a dataset with multiple records per person, each covering a time interval with the covariate value during that period. This is how you handle exposures like hypertension status that change over follow-up. Treating a time-varying covariate as fixed biases your estimates, sometimes substantially.

**Competing risks** need separate handling. The standard Cox model treats competing events as censored, which overestimates the cause-specific hazard when competing risks are common. Use cause-specific hazard models or the Fine-Gray subdistribution model depending on your question.

## Common Mistakes

- Assuming linearity for continuous covariates without checking. Modeling age as linear when the relationship with log-hazard is quadratic will give wrong answers.
- Forgetting there's no intercept. You can't reconstruct absolute rates from Cox output, only ratios.
- Comparing likelihood statistics across models with different sample sizes. Missing data on some covariates will drop cases. Always force the same sample.
- Using change-in-estimate alone to select confounders. Hazard ratios are non-collapsible, so apparent confounding may just be non-collapsibility. Let your DAG decide first.
- Treating time-varying exposures as fixed baseline values. This is particularly problematic for exposures that change meaningfully over follow-up (hypertension, smoking status, BMI).
- Ignoring violation of proportionality assumption. Crossing survival curves or diverging log-log plots mean the hazard ratio varies over time. Model that with time-interaction or stratify.

## Quick Reference

| Feature | Cox PH Model |
|---|---|
| Type | Semi-parametric |
| Baseline hazard | Unspecified, not estimated |
| Estimated quantity | Hazard ratio = exp(β) |
| Intercept | None |
| Censoring | Handled via partial likelihood |
| Model comparison | -2 log partial likelihood, chi-square |
| Key assumption | Proportional hazards (constant hazard ratio over time) |
| Proportionality checks | Log-log plot, time-interaction term, Schoenfeld residuals |
| Time-varying covariates | Supported via expanded dataset structure |
| Competing risks | Not handled by default, use specialized methods |
| Scale | Multiplicative (not additive) |
# Honesty Gates — in depth

Each gate below is a way a finding can die. Run the ones relevant to your claim; a finding that survives them all has earned *tentative* belief — nothing more. For each: what it catches, how to run it, the failure signature, and a key reference.

## 1. Negative control / placebo
- **Catches:** spurious structure, data leakage, look-ahead bias, plain bugs.
- **Run it:** re-run the *entire* pipeline on shuffled labels, randomized event dates, or an outcome that cannot be affected. The estimated effect should collapse to noise.
- **Failure signature:** the placebo "works" too → your pipeline is manufacturing the result, not measuring it. Fix the pipeline before trusting anything it produced.
- **Reference:** Lipsitch, Tchetgen Tchetgen & Cohen (2010), *Negative Controls: A Tool for Detecting Confounding and Bias*, Epidemiology.

## 2. Proper counterfactual — event-study difference-in-differences
- **Catches:** confounding; secular trends mistaken for treatment effects.
- **Run it:** estimate treated-vs-control differences across event time; inspect the **pre-event coefficients** for parallel trends before reading the post-event effect.
- **Failure signature:** non-flat pre-trends → the "effect" was already in motion; no causal read.
- **Reference:** Roth (2022), *Pretest with Caution: Event-Study Estimates After Testing for Parallel Trends*, AER: Insights. (Pre-trend tests are themselves underpowered — a passing one is weak comfort.)

## 3. Multiple-testing correction — false discovery rate
- **Catches:** the garden of forking paths; cherry-picking the one "significant" result.
- **Run it:** count **every** hypothesis tested across the whole family — including the ones you abandoned — and control the FDR (Benjamini–Hochberg; Benjamini–Yekutieli under dependence).
- **Failure signature:** significance that evaporates once you honestly count the tests.
- **Reference:** Benjamini & Hochberg (1995), JRSS-B; Benjamini & Yekutieli (2001), Annals of Statistics.

## 4. Out-of-sample — walk-forward
- **Catches:** overfitting; mistaking in-sample fit for discovery.
- **Run it:** fit on a rolling past window, evaluate on the next unseen window, advance, repeat. Only the out-of-sample track record counts as evidence.
- **Failure signature:** strong in-sample, weak or zero out-of-sample → you fit noise.

## 5. Backtest deflation — Deflated Sharpe Ratio & CPCV
- **Catches:** backtest overfitting when many configurations were tried; leakage in cross-validation.
- **Run it:** deflate the Sharpe for the number of trials, sample length, skew, and kurtosis; use **combinatorial purged cross-validation** with purging/embargo to stop train/test leakage.
- **Failure signature:** a Sharpe that looks great until you account for how many strategies you searched over.
- **Reference:** Bailey & López de Prado (2014), *The Deflated Sharpe Ratio*, Journal of Portfolio Management; López de Prado (2018), *Advances in Financial Machine Learning*, Wiley.

## 6. Honest intervals — conformal prediction
- **Catches:** false precision from intervals that assume an unvalidated model.
- **Run it:** wrap your predictor in split/inductive conformal prediction for distribution-free intervals with finite-sample marginal coverage.
- **Failure signature:** nominal 90% intervals that cover far less than 90% out-of-sample.
- **Reference:** Vovk, Gammerman & Shafer (2005), *Algorithmic Learning in a Random World*; Angelopoulos & Bates (2023), *A Gentle Introduction to Conformal Prediction*.

## 7. Tail modeling — extreme value theory
- **Catches:** "it never happens" risk from extrapolating a Gaussian into the tail.
- **Run it:** model exceedances with the generalized Pareto distribution (peaks-over-threshold) or block maxima with the GEV; estimate tail quantiles from the tail, not the center.
- **Failure signature:** realized extremes your model said were essentially impossible.
- **Reference:** Coles (2001), *An Introduction to Statistical Modeling of Extreme Values*; McNeil, Frey & Embrechts, *Quantitative Risk Management*.

## Further reading — why this is necessary
- Ioannidis (2005), *Why Most Published Research Findings Are False*, PLoS Medicine.
- Simmons, Nelson & Simonsohn (2011), *False-Positive Psychology*, Psychological Science.
- Gelman & Loken (2014), *The Statistical Crisis in Science*, American Scientist.

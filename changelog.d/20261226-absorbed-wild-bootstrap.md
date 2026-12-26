### Fixed
- **Wild cluster bootstrap with absorbed fixed effects**: with `inference="wild_bootstrap"`, the
  p-value and confidence interval of `TwoWayFixedEffects` (static, default `vcov_type`) and of
  `DifferenceInDifferences(absorb=)` with a time effect, or any effect that spans clusters, ignored
  the absorbed effects in each draw. They now equal those of the same model with explicit dummies
  (`fixed_effects=`), within the limits below. In simulated panels with 8 to 10 clusters most
  p-values change, by up to 0.09. The estimate and its standard error were right and stay the same up
  to rounding; they are now also accurate on panels where the within transformation stopped before it
  converged. Limits: when the absorbed effects other than the largest have more than 2,000 levels
  together, the fit still iterates (it warns when that does not converge, and tied draws can differ).
  With three or more effects, a part of them that is redundant up to about 1e-14 is treated as
  redundant without a warning, which can change the result if the outcome depends strongly on it.
  Also with three or more, the count of parameters behind the standard error is still approximate:
  when one effect is redundant given the others (state besides unit), it is too high, which widens
  the standard error and interval, or withholds all inference (NaN) when it reaches the number of
  observations.
  Effects whose levels each lie inside one cluster (unit effects with unit clusters) are not affected.
  `wild_bootstrap_se` is unchanged and now says that `X` must hold every regressor (#1164).

### Performance
- **Wild cluster bootstrap**: the draws are computed from one projection per cluster instead of one
  per draw. At 999 draws, fits with 1,000 to 4,000 clusters take about 30 percent less processor time
  and at most 70 percent of the memory; at 9,999 draws and 4,000 clusters, a third of the time. It is
  slower with many clusters and few draws, with one row per cluster (1.9 s instead of 1.3 s at 9,000
  clusters) and above the 2,000-level limit (2.5 s instead of 1.0 s with 42,000 levels).

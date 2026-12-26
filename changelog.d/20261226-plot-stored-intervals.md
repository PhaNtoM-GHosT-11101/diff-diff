### Behavioral Changes
- **`plot_event_study` draws the intervals that the fit stored**: a results object
  passed directly (`SunAbraham`, `StackedDiD`, `SpilloverDiD`, `LWDiD`,
  `ChaisemartinDHaultfoeuille`, and bootstrap fits of `ImputationDiD`, `TwoStageDiD`
  and `ContinuousDiD`) was drawn with `effect +/- z * se` at the `alpha` of the plot.
  The figure disagreed with `summary()` for bootstrap percentile intervals,
  t intervals and fits with another `alpha`. It now shows the stored intervals, as
  it does for `aggregate("event_study")` tables, and an `alpha` other than the
  level of the fit gives a `UserWarning` and has no effect. To change the level, fit
  the estimator with that `alpha`. `WooldridgeDiDResults.plot_event_study()`
  draws the stored t intervals too. Plots from `effects=`/`se=`, DataFrame rows whose
  band is missing or switched off (`use_cband=False`), and plots with an explicit `reference_period=` that normalizes the effects
  still compute intervals from the standard errors at `alpha`. Estimates and stored
  inference are unchanged; replace figures made with an earlier release. Fixes #1169.

### Fixed
- **`plot_event_study` ignored `reference_period=` for a
  `ChaisemartinDHaultfoeuille` results object**: the effects are now normalized to that
  horizon, as for its `aggregate("event_study")` table.
- **`WooldridgeDiDResults.plot_event_study(alpha=...)`** raised `TypeError`.

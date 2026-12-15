.. list-table::
   :widths: auto

   * - cfc.mean
     - hxm matrix, arithmetic mean of the same paths summarized by *cfc.median* and the bands.

   * - cfc.median
     - hxm matrix, pointwise median of the simulated paths. For a VAR fit the shocks use its selected *sigma* and the trend is continued automatically.

   * - cfc.bands
     - Array of :class:`band` structures, one per requested level: *level*, *lower*, *upper*, *q_lower*, *q_upper*. The first band is the headline band.

   * - cfc.effect
     - hxm matrix, scenario effect: for each parameter draw, the expected path with the conditions minus the expected path without them; pointwise median across draws.

   * - cfc.effect_bands
     - Array of :class:`band` structures, bands of the scenario effect.

   * - cfc.draws
     - (n_draws*h)xm matrix, every simulated path (rows (d-1)*h+1 to d*h belong to path d). Empty in the two results nested in a :func:`scenarioCompare` result.

   * - cfc.effect_draws
     - (n_draws*h)xm matrix, every draw's scenario effect, same layout. Empty in the two results nested in a :func:`scenarioCompare` result.

   * - cfc.shock_median
     - Named hxm matrix of pointwise medians of the signed shocks, aligned to *cfc.forecast_dates*.

   * - cfc.shock_bands
     - One :class:`band` per requested level. Its named hxm lower and upper tables use pointwise type-7 quantiles and align to *cfc.forecast_dates*.

   * - cfc.shock_draws
     - Named (n_draws*h)xm matrix of signed recursive structural shocks in the same draw-major order as *cfc.draws*. Shocks have unit variance before conditioning under each draw's covariance. They change if the fit's variables are reordered. A unit shock moves its own variable on impact by the corresponding diagonal entry of the draw's lower Cholesky factor, its innovation standard deviation given earlier variables. Empty in the results nested in :func:`scenarioCompare`.

   * - cfc.forecast_dates
     - hx1 vector, dates of the forecast steps when the fit is dated; empty otherwise.

   * - cfc.freq
     - String, frequency of the dates.

   * - cfc.h
     - Scalar, forecast horizon.

   * - cfc.m
     - Scalar, number of variables.

   * - cfc.n_draws
     - Scalar, number of simulated paths.

   * - cfc.constraint_path
     - hxm matrix, the path as given: missing values are free cells.

   * - cfc.averages
     - Nx3 matrix, the conditions on averages as given; empty if none.

   * - cfc.average_vars
     - Nx1 vector, the variable number of each averages row.

   * - cfc.method
     - String, "posterior draws" (:func:`bvarFit`) or "fixed coefficients" (:func:`varFit`).

   * - cfc.max_condition_residual
     - Scalar, the largest relative miss of any condition over all paths.

   * - cfc.seed
     - Scalar, the seed used.

   * - cfc.xreg_future
     - hxK matrix, future user exogenous values as supplied, without the generated VAR trend; empty if none.

   * - cfc.var_names
     - Mx1 string array, variable names.

   * - cfc.level
     - Vector, requested central masses in ascending order. The headline interval uses *cfc.level[1]*.

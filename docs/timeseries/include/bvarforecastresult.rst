.. list-table::
   :widths: auto

   * - fc.status
     - Scalar, 0 when the forecasts were computed. Any other value means that no forecast was computed, which can be seen only with ``on_error="return"``: 1 a fit with too few observations, 5 an internal error, 6 a missing or non-finite value in *xreg_future*, 7 a refused fit or an invalid input, 19 a covariance draw that is not positive definite.

   * - fc.status_message
     - String, the reason no forecast was computed. Empty when *fc.status* is 0.

   * - fc.median
     - hxm matrix, point forecasts: the pointwise median of the simulated paths, with the column names of the fitted data. It is the same whatever levels are requested.

   * - fc.mean
     - hxm matrix, pointwise mean of the same simulated paths.

   * - fc.bands
     - Array of :class:`band` structures, one per value in *fc.level*, in the same order: *level*, *q_lower* = (1 - *level*)/2, *q_upper* = (1 + *level*)/2, and the hxm matrices *lower* and *upper*, the quantiles of the simulated paths at *q_lower* and *q_upper*.

   * - fc.level
     - Vector, the central masses of the bands, in ascending order. The headline interval uses *fc.level[1]*.

   * - fc.forecast_dates
     - hx1 vector, dates of the forecast periods, continuing the dates of the fitted data. Empty when the fit has no dates.

   * - fc.freq
     - String, frequency of *fc.forecast_dates*: ``"annual"``, ``"quarterly"``, ``"monthly"``, ``"weekly"`` or ``"daily"``. Empty when there are no dates.

   * - fc.h
     - Scalar, forecast horizon.

   * - fc.m
     - Scalar, number of variables.

   * - fc.n_draws
     - Scalar, number of posterior draws used, one simulated path for each.

   * - fc.seed
     - Scalar, seed of the forecast simulation.

   * - fc.method
     - String, ``"conjugate_predictive_sim"``.

   * - fc.var_names
     - Mx1 string array, variable names of the fit.

   * - fc.xreg_future
     - hxK matrix, future values of the exogenous regressors as supplied. Empty matrix if none.

   * - fc.p
     - Scalar, lag order of the fit.

   * - fc.const
     - Scalar, 1 if the fit includes a constant.

   * - fc.n_total
     - Scalar, number of observations in the fit (T).

   * - fc.fit_settings
     - :class:`bvarControl` structure, the settings of the fit, as in *result.fit_settings*, except *xreg*, which is empty: the fit keeps the regressors.

   * - fc.sigma_prior_df
     - Degrees of freedom of the inverse-Wishart prior used by the conjugate fit. Empty for a fixed-covariance fit.

   * - fc.coefficient_prior_mean
     - Kxm matrix, the prior mean of B used by the fit.

   * - fc.residual_variances
     - String, how the fit's prior set its residual scales (``"ar_p"``, ``"ar_1"`` or ``"values"``).

   * - fc.residual_variances_values
     - Mx1 vector, the residual scales the fit's prior used.

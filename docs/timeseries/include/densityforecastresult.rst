.. list-table::
   :widths: auto

   * - dfc.median
     - hxm matrix, the point forecast: the median of the simulated futures at each horizon.

   * - dfc.mean
     - Empty. These forecasts report the median.

   * - dfc.bands
     - Array of :class:`band` structures, one per level: ``dfc.bands[i].lower`` and ``dfc.bands[i].upper`` are hxm matrices, the equal-tailed quantiles of the simulated futures at ``dfc.bands[i].level``.

   * - dfc.level
     - Vector, the central masses of *dfc.bands*, in ascending order.

   * - dfc.log_vol_mean
     - hxm matrix, mean over the futures of each shock's log variance.

   * - dfc.log_vol_median
     - hxm matrix, median over the futures of each shock's log variance.

   * - dfc.draws
     - (n_draws h)xm matrix, every simulated future behind the summaries. Future k is rows (k-1)h+1 to kh, ordered by horizon; variables are in columns.

   * - dfc.n_draws
     - Scalar, number of futures in the summaries and in *dfc.draws*.

   * - dfc.n_dropped_draws
     - Scalar, number of simulated futures left out of every output; see Remarks for the reasons.

   * - dfc.n_paths
     - Scalar, number of futures simulated per kept draw.

   * - dfc.unstable_draw_fraction
     - Scalar, the same field of the fit.

   * - dfc.explosive_redraw_rate
     - Scalar, :func:`tvpSvForecast` only: the share of future coefficient paths whose first proposal was explosive and was redrawn (fits with *stable* = 1 and *parameter_drift* = 1); 0 otherwise. Empty for :func:`bvarSvForecast`.

   * - dfc.forecast_dates
     - hx1 POSIX dates of the forecasts. Empty when the fit has no dates, fewer than three dates, or dates that are not evenly spaced by day, week, month, quarter or year.

   * - dfc.freq
     - String, frequency of the dates. ``""`` when *dfc.forecast_dates* is empty.

   * - dfc.h
     - Scalar, forecast horizon.

   * - dfc.m
     - Scalar, number of variables.

   * - dfc.seed
     - Scalar, random seed used.

   * - dfc.var_names
     - mx1 string array, variable names.

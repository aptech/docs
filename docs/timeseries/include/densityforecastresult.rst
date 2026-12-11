.. list-table::
   :widths: auto

   * - dfc.level
     - Vector, requested central masses in ascending order; the headline interval uses *dfc.level[1]*. Default = ``{ 0.68, 0.90 }``.

   * - dfc.bands
     - Array of :class:`band` structures with *level*, *q_lower*, *q_upper*, *lower* and *upper*.

   * - dfc.mean
     - hxm matrix, arithmetic mean across forecast paths. Empty for :func:`tvpSvForecast`, which reports the median as its point forecast.

   * - dfc.median
     - hxm matrix, median forecast across posterior draws.

   * - dfc.log_vol_mean
     - hxm matrix, mean forecast log-volatility per equation.

   * - dfc.log_vol_median
     - hxm matrix, median forecast log-volatility per equation.

   * - dfc.h
     - Scalar, forecast horizon.

   * - dfc.m
     - Scalar, number of variables.

   * - dfc.n_draws
     - Scalar, number of forecast paths in the summaries.

   * - dfc.mode
     - String, forecast mode used: ``"mean_path"`` or ``"simulate"``. Always ``"simulate"`` for :func:`tvpSvForecast`.

   * - dfc.var_names
     - Mx1 string array, variable names.

   * - dfc.draws
     - (dfc.n_draws * h) x m matrix, raw forecast paths. :func:`bvarSvForecast` fills it only when ``ctl.store_draws = 1``; :func:`tvpSvForecast` always fills it. Each path occupies h consecutive rows, ordered by horizon; variables are in columns.

   * - dfc.explosive_redraw_rate
     - Scalar, :func:`tvpSvForecast` only: the share of future coefficient paths whose first proposal was explosive and was redrawn (fits with *stable* = 1 and *parameter_drift* = 1); 0 otherwise. Empty for other forecasts.

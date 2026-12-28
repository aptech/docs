.. list-table::
   :widths: auto

   * - hd.hd
     - (m·n_obs) x m matrix of shock contributions, unchanged by the scalar df/ML covariance choice for a VAR fit. Rows (j-1)·n_obs+1 to j·n_obs hold the contribution of shock j; column i is variable i.

   * - hd.shocks
     - n_obs x m matrix, structural shocks, starting with the first usable innovation at data row p + 1. For a VAR fit their scale follows *fit.sigma*.

   * - hd.initial
     - n_obs x m matrix, baseline, the path without the shocks since the start of the sample: initial lag values plus the constant, trend and xreg terms propagated through the fitted VAR.

   * - hd.n_obs
     - Scalar, number of observations decomposed (T - p).

   * - hd.m
     - Scalar, number of variables.

   * - hd.var_names
     - Mx1 string array, variable names.

   * - hd.fit_type
     - String, ``"var"`` or ``"bvar"``.

   * - hd.max_abs_gap
     - Scalar, largest absolute difference between the data and the sum of the shock contributions and the baseline. It measures rounding only: the parts add up by construction.

   * - hd.hd_median
     - :func:`bvarFit` results with ``bands=1``: pointwise posterior median of *hd.hd*. Empty otherwise.

   * - hd.hd_bands
     - :func:`bvarFit` results with ``bands=1``: array of :class:`band` structures, one per level.

   * - hd.level
     - Vector, central masses of *hd.hd_bands*. Empty if no bands.

   * - hd.n_draws
     - Scalar, posterior draws used for the bands. 0 if no bands.

   * - hd.fit_dates
     - n_obs x 1 vector, date of each decomposed observation. Empty when the data had no dates.

   * - hd.freq
     - String, frequency of *hd.fit_dates*, for example ``"quarterly"``. Empty when the data had no dates.

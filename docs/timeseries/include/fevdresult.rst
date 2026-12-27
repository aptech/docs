.. list-table::
   :widths: auto

   * - fevd.fevd
     - h·m x m matrix of variance shares: point estimates for :func:`varFit` and :func:`vecmFit` results, pointwise posterior medians otherwise. Rows b·m+1 to (b+1)·m hold the (b+1)-step decomposition; element [i, j] is the share of variable i's forecast error variance due to shock j.

   * - fevd.fevd_mean
     - Posterior means of the shares calculated within each draw, with the layout of *fevd.fevd*. :func:`plotFevd` uses these means for Bayesian fits. Empty for classical fits.

   * - fevd.bands
     - Array of :class:`band` structures containing posterior credible bands, one per level, with the layout of *fevd.fevd*. Empty for classical results and when intervals are turned off.

   * - fevd.interval_method
     - String, ``"posterior"`` for credible bands or ``"none"`` when there are no share bands.

   * - fevd.level
     - Vector, central masses of the bands. Empty for point shares.

   * - fevd.fevd_point
     - :func:`bvarFit` results with Cholesky identification: shares evaluated at the posterior mean coefficients and covariance matrix. Empty otherwise.

   * - fevd.h
     - Scalar, number of forecast horizons.

   * - fevd.m
     - Scalar, number of variables.

   * - fevd.n_draws
     - Scalar, number of posterior draws used, counting accepted draws for sign identification. Zero for classical fits.

   * - fevd.fit_type
     - String, the fit type of the responses, as *irf.fit_type*: ``"var"``, ``"bvar"``, ...

   * - fevd.bands_message
     - String. For a :func:`varFit` result whose responses have bands, says that the variance shares are point estimates only. Otherwise a copy of *irf.bands_message*. Empty when there is no message.

   * - fevd.var_names
     - Mx1 string array, variable names.

   * - fevd.shock_names
     - Mx1 string array, shock names.

   * - fevd.shown_shocks
     - Vector, columns of *fevd.fevd* that are identified shocks: every column, except under sign identification, where only the restricted shocks are identified.

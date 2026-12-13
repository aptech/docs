.. list-table::
   :widths: auto

   * - fevd.fevd
     - h·m x m matrix of variance shares: point estimates for a :func:`varFit` result, pointwise posterior medians otherwise. Rows b·m+1 to (b+1)·m hold the (b+1)-step decomposition; element [i, j] is the share of variable i's forecast error variance due to shock j.

   * - fevd.bands
     - Array of :class:`band` structures, one per level, with the layout of *fevd.fevd*: pointwise credible bands for posterior results, bias-corrected bootstrap bands for :func:`varFit` results whose responses carry bootstrap bands.

   * - fevd.level
     - Vector, central masses of the bands. Empty for point shares.

   * - fevd.fevd_point
     - :func:`bvarFit` results with Cholesky identification: shares at the posterior mean. Empty otherwise.

   * - fevd.h
     - Scalar, number of forecast horizons.

   * - fevd.m
     - Scalar, number of variables.

   * - fevd.n_draws
     - Scalar, number of posterior draws used, or of bootstrap replicates for :func:`varFit` results with bands. 0 for point shares.

   * - fevd.fit_type
     - String, the fit type of the responses, as *irf.fit_type*: ``"var"``, ``"bvar"``, ...

   * - fevd.bands_message
     - String, :func:`varFit` results: *irf.bands_message*, which says why the bands are missing or reports on the bias correction. ``""`` otherwise.

   * - fevd.var_names
     - Mx1 string array, variable names.

   * - fevd.shock_names
     - Mx1 string array, shock names.

   * - fevd.shown_shocks
     - Vector, columns of *fevd.fevd* that are identified shocks: every column, except under sign identification, where only the restricted shocks are identified.

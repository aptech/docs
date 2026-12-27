.. list-table::
   :widths: auto

   * - irf.irf
     - (h+1)·m x m matrix, the responses: point estimates for a :func:`varFit` or :func:`vecmFit` result, using its chosen residual covariance, pointwise posterior medians otherwise. Rows h·m+1 to (h+1)·m hold horizon h; element [i, j] of that block is the response of variable i to shock j. The first block (h = 0) is the impact matrix. Each column is scaled to the shock size in *irf.shock_size* and *irf.shock_scale*.

   * - irf.bands
     - Array of :class:`band` structures, one per level: credible bands for posterior fits, bootstrap or delta bands for :func:`varFit` results (see Remarks of :func:`irfCompute`). ``irf.bands[k].lower`` and ``irf.bands[k].upper`` have the layout of *irf.irf*; ``irf.bands[k].level`` is the central mass.

   * - irf.interval_method
     - String, the method used for the response bands. ``"none"`` for points only.

   * - irf.level
     - Vector, central masses of the bands. Empty for point responses only.

   * - irf.cirf
     - Cumulative responses (sum of the responses from horizon 0 to h), same layout as *irf.irf*. Empty unless ``cumulative=1``. For posterior fits each draw, and for bootstrap bands each replicate, is cumulated before summarizing.

   * - irf.cirf_bands
     - Array of :class:`band` structures for *irf.cirf* (results with bands and ``cumulative=1``).

   * - irf.irf_point
     - :func:`bvarFit` results with Cholesky identification: responses at the posterior mean of the coefficients and covariance matrix, to shocks of the size in *irf.shock_size* and *irf.shock_scale*. Empty otherwise.

   * - irf.fevd, irf.fevd_mean, irf.fevd_bands
     - Posterior medians, means and credible bands of the shares calculated within each draw. Each matrix has the layout of *fevd.fevd* in :func:`fevdCompute`. With ``interval_method="none"``, only the bands are empty. These fields are empty for classical fits and :func:`tvpSvFit` results.

   * - irf.fevd_point
     - For :func:`bvarFit` with Cholesky identification, the shares evaluated at the posterior mean coefficients and covariance matrix. Empty otherwise.

   * - irf.h
     - Scalar, last horizon (responses include horizon 0).

   * - irf.m
     - Scalar, number of variables.

   * - irf.var_names
     - Mx1 string array, names of the response variables.

   * - irf.shock_names
     - Mx1 string array, names of the shocks (columns). Under Cholesky and generalized identification these are the variable names; under sign identification the names given in the restrictions, with ``shock1``, ``shock2``, ... for unnamed shocks.

   * - irf.identification
     - String, ``"cholesky"``, ``"generalized"``, ``"sign"`` or ``"long_run"``.

   * - irf.shock_size
     - String, the shock size: ``"one_sd"`` or ``"unit_own_impact"``; :func:`tvpSvFit` results also ``"average"``. A :func:`bvarSvFit` result's ``"one_sd"`` is one standard deviation at the last sample period. A number given as *shock_size* gives ``"unit_own_impact"``, with the number in *irf.shock_scale*.

   * - irf.shock_scale
     - Scalar, the impact of each shock on its own variable when *shock_size* was a number; 1 otherwise.

   * - irf.fit_date
     - :func:`tvpSvFit` results: the fit date of the responses, as stored in *fit.fit_dates*. Empty for other fits.

   * - irf.compare_to
     - :func:`tvpSvFit` results with *compare_to*: the subtracted fit date; *irf.irf* and *irf.bands* then summarize the per-draw differences. Empty otherwise.

   * - irf.fit_type
     - String, ``"var"``, ``"bvar"``, ``"bvar_sv"``, ``"tvp_sv"``, or ``"VECM, rank r"`` with the fitted rank for :func:`vecmFit` results.

   * - irf.n_draws
     - Scalar, number of posterior draws used: the kept draws for :func:`bvarSvFit` and :func:`tvpSvFit` results, and the accepted draws under sign identification; for :func:`varFit` results the number of bootstrap replicates (0 for delta or classical point responses only).

   * - irf.restrictions
     - Nx4 string array, sign identification only: the restrictions as resolved against the fit (variable, shock, horizons, sign).

   * - irf.n_unstable_draws
     - Scalar, how many VARs have a root on or outside the unit circle. :func:`varFit` bootstrap bands: the least-squares refits with such a root. Finite paths are retained. The Pope method skips the slope correction on these refits. Long-run :func:`bvarFit` responses, and Cholesky responses of :func:`bvarSvFit` results: the posterior draws that have one; they are used like the others. 0 for other results, also where such draws exist.

   * - irf.n_singular_long_run_draws
     - Scalar, long-run :func:`bvarFit` responses: posterior draws left out because their long-run impact matrix cannot be computed. 0 otherwise.

   * - irf.zero_weights
     - String, prior used for zero restrictions. ``"irf"`` for impulse responses or ``"structural"`` for structural coefficients. ``""`` without zero restrictions.

   * - irf.weight_ess
     - Scalar, :func:`bvarFit` responses with zero restrictions: effective sample size of the weights of the accepted draws. 0 otherwise.

   * - irf.bands_message
     - String, reason for missing bands or a diagnostic about instability or bias correction. Empty when there is no message.

   * - irf.n_draws_attempted
     - Scalar, sign identification: attempts, each one posterior draw and one rotation (by default); with *max_tries* given, posterior draws tried.

   * - irf.n_draws_accepted
     - Scalar, sign identification: accepted draws, those with a rotation that satisfies every restriction.

   * - irf.draw_accept_rate
     - Scalar, *n_draws_accepted* / *n_draws_attempted*.

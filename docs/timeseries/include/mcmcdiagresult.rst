.. list-table::
   :widths: auto

   * - dx.converged
     - Scalar, 1 if *max_rhat* < *rhat_threshold* and both *min_bulk_ess* and *min_tail_ess* > *min_ess*, 0 otherwise. Defaults are 1.01 and 400.
   * - dx.max_rhat
     - Scalar, worst (highest) split R-hat across the parameters.
   * - dx.min_bulk_ess
     - Scalar, worst (lowest) bulk effective sample size.
   * - dx.min_tail_ess
     - Scalar, worst (lowest) tail effective sample size.
   * - dx.b_rhat
     - Split R-hat of each VAR coefficient: a Kxm matrix for :func:`bvarSvFit`; for :func:`tvpSvFit`, one row per fit date and one column per coefficient.
   * - dx.b_bulk_ess
     - Bulk effective sample size of each VAR coefficient, with the layout of *dx.b_rhat*.
   * - dx.sv_mu_rhat
     - mx1 vector, R-hat of each shock's log-variance level. Empty for :func:`tvpSvFit` results.
   * - dx.sv_phi_rhat
     - mx1 vector, R-hat of each shock's log-variance persistence. Empty for :func:`tvpSvFit` results.
   * - dx.sv_sigma2_rhat
     - mx1 vector, R-hat of each shock's log-variance innovation variance. Empty for :func:`tvpSvFit` results.
   * - dx.phi_accept_rate
     - mx1 vector, Metropolis-Hastings acceptance rate of each persistence parameter. Empty for :func:`tvpSvFit` results.
   * - dx.n_warnings
     - Scalar, number of warnings. Values that miss the thresholds supplied to :func:`mcmcDiagnostics` are counted, and for :func:`bvarSvFit` results also other checks, such as a low acceptance rate. For those results it can be above 0 when *dx.converged* is 1.
   * - dx.n_draws
     - Scalar, number of kept draws the diagnostics used.
   * - dx.m
     - Scalar, number of variables.
   * - dx.var_names
     - mx1 string array, variable names.
   * - dx.min_ess_quantity
     - Name of the quantity with the smallest measured bulk or tail ESS. Empty when no ESS is measured.
   * - dx.recommended_draws
     - Sweeps after burn-in (a value for *n_draws*) projected to reach *min_ess* at the smallest measured ESS. Empty when *min_ess* is 0 or no ESS is measured.
   * - dx.tvp_diagnostics
     - :func:`tvpSvFit` results: one row per monitored quantity, with columns block, i, j, fit-date index, R-hat, bulk ESS and tail ESS. Empty for :func:`bvarSvFit` results.

.. list-table::
   :widths: auto

   * - result.fit_settings
     - :class:`bvarControl` structure, the settings the fit used, with resolved values: *sigma_prior_df* (m+2 when given as ``{}``) and *lag1_prior_mean* (one value per variable).

   * - result.m
     - Scalar, number of endogenous variables.

   * - result.p
     - Scalar, lag order.

   * - result.n_obs
     - Scalar, effective number of observations (T - p).

   * - result.n_total
     - Scalar, total number of observations (T).

   * - result.const
     - Scalar, 1 if a constant was included.

   * - result.var_names
     - Mx1 string array, variable names.

   * - result.prior
     - String, ``"minnesota"``.

   * - result.coefficient_prior_mean
     - Kxm matrix, the prior mean of B. Only each variable's coefficient on its own first lag can be nonzero.

   * - result.residual_variances
     - String, how the prior's residual scales were set (``"ar_p"``, ``"ar_1"`` or ``"values"``).

   * - result.residual_variances_values
     - Mx1 vector, the residual scales the prior used.

   * - result.b_mean
     - Kxm matrix, posterior mean of B.

   * - result.b_median
     - Kxm matrix, posterior median of B.

   * - result.b_sd
     - Kxm matrix, posterior standard deviation of B.

   * - result.b_bands
     - Array of :class:`band` structures, one per requested level in ascending order (the *level* keyword of :func:`bvarFit`; default one band at 0.68). *result.b_bands[i].lower* and *result.b_bands[i].upper* are Kxm matrices, the exact (1 - *level*)/2 and (1 + *level*)/2 posterior quantiles of each coefficient of B at *result.b_bands[i].level* (each coefficient is Student-t; the draws are not used). At the default 0.68 they are the 16% and 84% quantiles.

   * - result.level
     - Vector, the central masses of *result.b_bands*, in ascending order.
   * - result.sigma_mean
     - mxm matrix, posterior mean of the error covariance :math:`\Sigma`.

   * - result.b_post
     - Kxm matrix, exact analytic posterior coefficient matrix (conjugate
       Minnesota prior only; empty otherwise). For the conjugate posterior the
       coefficient distribution is symmetric, so this single matrix is the
       posterior mean, median, and mode, with no simulation noise.

   * - result.sigma_post_mean
     - mxm matrix, analytic posterior mean of :math:`\Sigma`,
       :math:`S_{post}/(\alpha_{post}-m-1)` (conjugate prior only; empty
       otherwise, and empty when :math:`\alpha_{post} \le m+1`). This is the
       Bayes point summary of the error covariance.

   * - result.sigma_post_mode
     - mxm matrix, analytic posterior mode of :math:`\Sigma`,
       :math:`S_{post}/(\alpha_{post}+m+1)` (conjugate prior only; empty
       otherwise). This is the plug-in covariance used by Giannone, Lenza,
       and Primiceri (2015); use it to reproduce GLP-style impulse response
       and forecast calculations exactly.

   * - result.log_ml
     - Scalar, log marginal likelihood. Only available for conjugate Minnesota prior; missing otherwise.

   * - result.companion_mean
     - (mp)x(mp) matrix, companion matrix at the posterior mean of the coefficients (*result.b_post*). Its largest eigenvalue modulus and the stationary flag come from :func:`varFitInspect`.

   * - result.residuals
     - (T-p)xm matrix, residuals at the posterior center *b_post*.

   * - result.fitted
     - (T-p)xm matrix, fitted values at *b_post*.

   * - result.b_draws
     - (n_draws K)xm matrix, posterior draws of B stacked: draw d is rows (d-1)K+1 to dK. Each K-row block has equations in columns and rows ordered as constant (when present), lag 1 through lag p (each block in variable order), then exogenous regressors in *xreg* column order. No trend is added. The coefficient summaries and prior-mean matrix use this same row order.

   * - result.sigma_draws
     - (n_draws m)xm matrix, posterior draws of :math:`\Sigma` stacked: draw d is rows (d-1)m+1 to dm.

   * - result.y
     - Txm matrix, original data.

   * - result.xreg
     - TxK matrix, exogenous regressors. Empty matrix if none.

   * - result.dates
     - Tx1 POSIX dates of the data (empty if undated).

   * - result.freq
     - String, frequency of the dates (``""`` if undated).

   * - result.n_draws
     - Scalar, number of retained draws.

   * - result.n_kept
     - Scalar, number of draws a later procedure can read: all the retained draws, equal to *result.n_draws*. The *n_draws* keyword of :func:`bvarForecast` and the other procedures that read draws takes at most this many.

   * - result.seed
     - Scalar, RNG seed used.

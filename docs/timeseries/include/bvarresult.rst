.. list-table::
   :widths: auto

   * - result.fit_settings
     - :class:`bvarControl` structure, the settings the fit used. *lag1_prior_mean* holds one value per variable. *sigma_prior_df* stays empty when omitted. *fixed_covariance* and *cross_shrinkage* are resolved under ``"minnesota_fixed"``.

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
     - String, ``"minnesota"`` or ``"minnesota_fixed"``.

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
     - Array of :class:`band` structures, one per requested level in ascending order (the *level* keyword of :func:`bvarFit`; default one band at 0.68). *result.b_bands[i].lower* and *result.b_bands[i].upper* are Kxm matrices, the exact (1 - *level*)/2 and (1 + *level*)/2 posterior quantiles of each coefficient of B at *result.b_bands[i].level* (normal given the fixed covariance under ``"minnesota_fixed"``, and Student-t under ``"minnesota"``). These quantiles are computed directly from the posterior. At the default 0.68 they are the 16% and 84% quantiles.

   * - result.level
     - Vector, the central masses of *result.b_bands*, in ascending order.
   * - result.sigma_mean
     - mxm matrix, posterior mean of the error covariance :math:`\Sigma`. Under ``"minnesota_fixed"``, all three covariance summaries equal the fixed covariance.

   * - result.b_post
     - Kxm matrix, exact posterior coefficient mean, median and mode. The
       coefficient marginals are Student-t under ``"minnesota"`` and normal
       under ``"minnesota_fixed"``.

   * - result.sigma_post_mean
     - mxm matrix, analytic posterior mean of :math:`\Sigma`,
       :math:`S_{post}/(\alpha_{post}-m-1)` under ``"minnesota"``.
       The fixed covariance under ``"minnesota_fixed"``.

   * - result.sigma_post_mode
     - mxm matrix, analytic posterior mode of :math:`\Sigma`,
       :math:`S_{post}/(\alpha_{post}+m+1)` under ``"minnesota"``.
       The fixed covariance under ``"minnesota_fixed"``.

   * - result.sigma_prior_df
     - Resolved degrees of freedom of the inverse-Wishart prior under
       ``"minnesota"``. Empty under ``"minnesota_fixed"``.

   * - result.log_ml
     - Scalar, natural log marginal likelihood. Under ``"minnesota_fixed"``, it is conditional on the selected error covariance.
       All three fixed choices estimate the covariance from the fitting sample
       unless residual variances are supplied for ``"ar_diag"``. The conjugate
       fit integrates out the covariance, so its score cannot be compared with
       the conditional scores. Comparisons across fixed choices also reflect
       how the covariance was estimated.

   * - result.status
     - Scalar. Nonzero values record a fit refusal when *on_error* is ``"return"``.

       - 0 — Fit succeeded.
       - 1 — Too few observations for the model.
       - 2 — Singular matrix in the posterior computation.
       - 4 — Invalid input or settings.
       - 5 — Internal estimation failure.
       - 6 — Missing or non-finite value in *y* or *xreg*.
       - 21 — Too few observations to estimate the AR residual variances with ``"minnesota_fixed"``. The default conjugate route returns status 4 in this case.
       - 22 — The auxiliary AR regression is rank deficient or cannot produce positive finite residual variances.
       - 23 — Too few residual degrees of freedom to estimate the fixed covariance.
       - 24 — The auxiliary VAR regression for the fixed covariance is rank deficient.
       - 25 — The fixed covariance is not positive definite.
       - 26 — The fixed-covariance coefficient posterior could not be factored.

   * - result.status_message
     - String, the fit refusal message. Empty on success.

   * - result.companion_mean
     - (mp)x(mp) matrix, companion matrix at the posterior mean of the coefficients (*result.b_post*). Its largest eigenvalue modulus and the stationary flag come from :func:`varFitInspect`.

   * - result.residuals
     - (T-p)xm matrix, residuals at the posterior center *b_post*.

   * - result.fitted
     - (T-p)xm matrix, fitted values at *b_post*.

   * - result.b_draws
     - (n_draws K)xm matrix, posterior draws of B stacked: draw d is rows (d-1)K+1 to dK. Each K-row block has equations in columns and rows ordered as constant (when present), lag 1 through lag p (each block in variable order), then exogenous regressors in *xreg* column order. No trend is added. The coefficient summaries and prior-mean matrix use this same row order.

   * - result.sigma_draws
     - (n_draws m)xm matrix, error covariances stacked, with draw d in rows (d-1)m+1 to dm. Every block equals the fixed covariance under ``"minnesota_fixed"``.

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

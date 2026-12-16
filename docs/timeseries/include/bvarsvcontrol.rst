.. list-table::
   :widths: auto

   * - ctl.p
     - Scalar, required lag order. Default = ``{}``; set *ctl.p* or pass ``p=`` when fitting.

   * - ctl.const
     - Scalar, 1 to include a constant, 0 to leave it out. Default = 1. Must be a scalar 0 or 1.

   * - ctl.prior
     - String, coefficient prior. ``"minnesota"`` is the default and the only choice in this release. ``"flat"`` and ``"horseshoe"`` are refused.

   * - ctl.overall_tightness
     - Scalar, Minnesota prior tightness: the prior standard deviation of each variable's coefficient on its own first lag. Default = 0.2.

   * - ctl.cross_tightness
     - Scalar, multiplies the prior standard deviation of the lags of other variables (Minnesota only). Default = 0.5.

   * - ctl.lag_decay
     - Scalar, how much harder longer lags are pulled toward 0: the prior standard deviation at lag *l* is the one at lag 1 divided by *l* to the power *lag_decay*. Default = 1.

   * - ctl.lag1_prior_mean
     - Scalar or vector, prior mean of each variable's coefficient on its own first lag: one value for every variable or one per variable, each in [0,1]. 1 = random walk, 0 = white noise. Default = 1. With SSVS on, every value must be 1.

   * - ctl.const_prior
     - String, prior variance of the constants.

       ========================= ====================================================================
       ``"fixed"``               *ctl.const_prior_variance* times the equation's residual variance. (Default)
       ``"litterman_coupled"``   (*overall_tightness* times *const_tightness*) squared, times the equation's residual variance.
       ========================= ====================================================================

   * - ctl.const_prior_variance
     - Scalar, used with ``"fixed"``. Default = 1e7.

   * - ctl.const_tightness
     - Scalar, used only with ``"litterman_coupled"``. Default = 1e4.

   * - ctl.exogenous_scale
     - Scalar, prior standard deviation of the coefficients on exogenous regressors, relative to the equation's residual standard deviation. Default = 1.

   * - ctl.soc_tightness
     - Positive scalar, sum-of-coefficients prior. Default = ``{}`` (off). Zero is refused.

   * - ctl.sur_tightness
     - Positive scalar, single-unit-root prior. Default = ``{}`` (off). Zero is refused.

   * - ctl.sur_regressor_values
     - String, the values of the exogenous regressors in the single-unit-root dummy observation: ``"early_mean"`` (default), each regressor's mean over the first p rows, or ``"zero"``.

   * - ctl.residual_variances
     - String, how the residual variances that scale the prior are found. ``"ar_p"`` (default) uses an AR(p) with a constant for each variable, on the full sample. ``"ar_1"`` drops the first p rows and fits an AR(1) with a constant.

   * - ctl.residual_variances_values
     - Vector of M positive values, used instead of the computed residual variances. Default = ``{}`` (computed from the data).

   * - ctl.b_prior_var
     - Scalar, prior variance for the flat prior. Not used in this release, because the flat prior is refused. Default = 10.

   * - ctl.ssvs
     - Scalar, 1 to turn on SSVS variable selection, 0 to turn it off. Default = 0.

   * - ctl.ssvs_c0
     - Scalar, SSVS spike: multiplies each lag coefficient's least-squares standard error. Default = 0.01.

   * - ctl.ssvs_c1
     - Scalar, SSVS slab: multiplies each lag coefficient's least-squares standard error. Default = 100.

   * - ctl.ssvs_pi_b
     - Scalar, prior inclusion probability of each lag coefficient. Default = 0.5.

   * - ctl.ssvs_u_tau0
     - Scalar, SSVS spike standard deviation of each entry of L below the diagonal. Default = 0.001.

   * - ctl.ssvs_u_tau1
     - Scalar, SSVS slab standard deviation of each entry of L below the diagonal. Default = 1.

   * - ctl.ssvs_pi_u
     - Scalar, prior inclusion probability of each entry of L below the diagonal. Default = 0.5.

   * - ctl.n_draws
     - Scalar, number of sampler sweeps after burn-in. Default = 20000.

   * - ctl.n_burn
     - Scalar, number of burn-in sweeps, which are discarded. Default = 20000.

   * - ctl.keep_every
     - Scalar, keep one draw out of every *keep_every* sweeps after burn-in. Must not exceed *n_draws*. Default = 10.

   * - ctl.seed
     - Scalar, random seed. Default = 42.

   * - ctl.level
     - Scalar or ascending vector, central masses of the credible bands, each strictly between 0 and 1. Default = 0.68.

   * - ctl.use_asis
     - Scalar, 1 to interweave two parameterizations in the volatility step (Kastner and Fruhwirth-Schnatter 2014), 0 to turn this off. Default = 1.

   * - ctl.xreg
     - TxK matrix, exogenous regressors. Default = ``{}`` (none).

   * - ctl.quiet
     - Scalar, 1 to suppress printed output. Default = 0. Must be a scalar 0 or 1.

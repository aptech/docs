.. list-table::
   :widths: auto

   * - ctl.p
     - Scalar, required lag order. Default = ``{}``; set *ctl.p* or pass ``p=`` before fitting.

   * - ctl.const
     - Scalar, 1 to include a constant in each equation, 0 to leave it out. Default = 1. Must be a scalar 0 or 1.

   * - ctl.prior
     - String, ``"minnesota"`` (default, random error covariance) or ``"minnesota_fixed"`` (fixed error covariance).

   * - ctl.fixed_covariance
     - String, under ``"minnesota_fixed"``. ``"ar_diag"`` uses the prior's residual variances on the diagonal. ``"var_diag"`` uses the diagonal of the OLS VAR residual covariance. ``"var_full"`` uses the full OLS VAR residual covariance. An empty string resolves to ``"ar_diag"``.

   * - ctl.cross_tightness
     - Positive scalar under ``"minnesota_fixed"``. Multiplies the prior standard deviation of other variables' lags. An empty matrix resolves to 0.5.

   * - ctl.overall_tightness
     - Scalar, how hard the prior pulls the coefficients toward its center: roughly the prior standard deviation of each variable's coefficient on its own first lag. Smaller values pull harder. Default = 0.2.

   * - ctl.lag_decay
     - Scalar, how much harder longer lags are pulled: the prior standard deviation for lag *l* is the one for lag 1 divided by :math:`l^{\text{lag\_decay}}`. Default = 1.

   * - ctl.lag1_prior_mean
     - Prior mean of each variable's coefficient on its own first lag: one value for every variable, or a vector with one value per variable, each in [0,1] (one value per variable for :func:`bvarFit` and :func:`bvarPriorSelect`). Same as the *lag1_prior_mean* keyword. After a fit, *fit_settings.lag1_prior_mean* holds the value used for each variable.

       ===== =====================================================
       1.0   Random walk prior (for levels data). (Default)
       0.0   White noise prior (for stationary/growth rate data).
       ===== =====================================================

   * - ctl.soc_tightness
     - Scalar, sum-of-coefficients prior. A positive value pulls the sum of each variable's own-lag coefficients toward 1. Default = ``{}`` (off). Available under ``"minnesota"``.

   * - ctl.sur_tightness
     - Scalar, single-unit-root prior. A positive value pulls the system toward a common stochastic trend. Default = ``{}`` (off). Available under ``"minnesota"``.

   * - ctl.sur_regressor_values
     - String, sets the *xreg* entries in the single-unit-root dummy observation.
       With ``"early_mean"`` (default), each entry is the mean of that regressor's
       first *p* values divided by *sur_tightness*. With ``"zero"``, each entry
       is zero. This setting has no effect when *sur_tightness* is empty or
       *xreg* is absent. Set it through *ctl* only.

   * - ctl.const_prior
     - String, the prior on the constants.

       ========================= ===============================================================
       ``"fixed"``               A fixed, very wide prior variance *ctl.const_prior_variance*. (Default)
       ``"litterman_coupled"``   Variance :math:`(\text{overall\_tightness} \cdot \text{const\_tightness})^2`, which changes with the overall tightness.
       ========================= ===============================================================

   * - ctl.const_prior_variance
     - Scalar, prior variance scale of the constants under ``"fixed"``. Default = 1e7. Under ``"minnesota_fixed"``, the constant's prior variance is this scale times the equation's residual variance.

   * - ctl.const_tightness
     - Scalar, used only under ``"litterman_coupled"`` (see *ctl.const_prior*). Default = 1e4.

   * - ctl.exogenous_scale
     - Positive scalar, prior standard deviation of the coefficients on exogenous regressors (*xreg*), relative to the equation's error standard deviation under ``"minnesota"``. Under ``"minnesota_fixed"``, it multiplies the AR residual standard deviation used to scale the prior, or the square root of a supplied variance. Default = 1.

   * - ctl.sigma_prior_df
     - Scalar, degrees of freedom of the inverse-Wishart prior on the error covariance. Under ``"minnesota"``, the default ``{}`` resolves to M+2 and an explicit value must exceed M+1 and be at most 100000. The resolved value is stored in *result.sigma_prior_df*. Under ``"minnesota_fixed"``, leave this empty.

   * - ctl.residual_variances
     - String, how the residual scales that set the prior's units are found.

       ``"ar_p"`` (default) uses each variable's AR(p) on the full
       training sample. Under ``"minnesota_fixed"`` the auxiliary AR follows
       *ctl.const* and excludes *xreg*. The divisor is the number of AR
       response rows minus the number of AR regressors. Under
       ``"minnesota"`` it always includes a constant.
       ``"ar_1"`` drops the first p rows, then fits AR(1) with a constant,
       dividing RSS by Traw-p-3, as Giannone, Lenza & Primiceri (2015).

   * - ctl.residual_variances_values
     - Positive Mx1 or 1xM vector, used instead of the method. Default = empty. A *residual_variances* keyword (including a method mark) clears these inherited values for that call. Values supplied as a keyword in the same call still win.

   * - ctl.n_draws
     - Scalar, number of posterior draws. Default = 5000.

   * - ctl.seed
     - Scalar, random number seed, an integer from 0 to 9007199254740991. Default = 42.

   * - ctl.level
     - Scalar or ascending vector, central masses of the coefficient bands *result.b_bands*. Default = 0.68.
   * - ctl.xreg
     - TxK matrix, exogenous regressors. Default = empty (none).

   * - ctl.quiet
     - Scalar, 1 to suppress printed output. Default = 0. Must be a scalar 0 or 1.

   * - ctl.on_error
     - String, ``"stop"`` (default) ends the program when the fit is refused; ``"return"`` returns the result with *status* and *status_message* set and prints no refusal message. The *on_error* keyword overrides it.

   * - ctl.choose_by
     - String, the objective of a prior search (:func:`bvarPriorSelect`, or :func:`bvarFit` with a setting marked by :func:`bvarChoose`): ``"map"`` (default) chooses by marginal likelihood plus the Giannone, Lenza & Primiceri (2015) priors on what is chosen, ``"ml"`` by marginal likelihood alone. The control holds values only: what a search chooses is marked in the call, never stored here.

   * - ctl.exogenous_tightness
     - Kept for other estimators; :func:`bvarFit` does not use it. Its conjugate prior treats a variable's own lags and other variables' lags alike, apart from each variable's scale.

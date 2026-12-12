.. list-table::
   :widths: auto

   * - ctl.error
     - Scalar, error specification.

       === ==================================================================
       -1  Additive error in :func:`etsFit`; both error types are searched
           in :func:`autoEts`. (Default)
       0   Additive error. :func:`autoEts` searches only additive-error
           models.
       1   Multiplicative error, which needs strictly positive data.
           :func:`autoEts` searches only multiplicative-error models.
       === ==================================================================

   * - ctl.trend
     - Scalar, trend specification.

       === ===========================================================
       -1  :func:`autoEts` chooses the model. (Default)
       0   No trend.
       1   Additive trend.
       2   Damped additive trend.
       === ===========================================================

       In :func:`etsFit`, -1 in *ctl.trend* or *ctl.season* hands the whole
       choice to :func:`autoEts`, so a fixed value of the other is not kept.
       The search of :func:`autoEts` does not use the values of *ctl.trend*
       or *ctl.season*.

   * - ctl.season
     - Scalar, seasonal specification.

       === ================================================================
       -1  :func:`autoEts` chooses the model (see *ctl.trend*). (Default)
       0   No seasonal component.
       1   Additive seasonality.
       2   Multiplicative seasonality, which needs strictly positive data.
       === ================================================================

   * - ctl.period
     - Scalar, seasonal period, a whole number of at least 1. Use 1 for non-seasonal series. A fixed seasonal model in :func:`etsFit` (*ctl.season* 1 or 2) needs a period from 2 to 24. Default = 1.

   * - ctl.max_iters
     - Scalar, maximum iterations of each Nelder-Mead run, a whole number of at least 1. The fit restarts from its best point until a run no longer improves the likelihood, so the total can exceed this. Default = 2000.

   * - ctl.tol
     - Scalar, relative convergence tolerance, a number above 0: a run stops when the objective values in the simplex agree to *tol* times (1 + \|objective\|). The second search of :func:`autoEts` uses 1e-12, or *tol* if it is smaller. Default = 1e-8.

   * - ctl.optimizer_scale_policy
     - Scalar, Nelder-Mead coordinate scaling policy, a whole number from 0 to 5. Default = 0.

       === =========================================================================
       0   Unscaled optimizer coordinates.
       1   Scale level, trend, and additive seasonal states by the data level scale.
       2   Scale trend by a robust first-difference scale.
       3   Same as 2, but disable scaling for period-1 trended models.
       4   Use capped state scales.
       5   Disable scaling for period-1 trended models.
       === =========================================================================

   * - ctl.quiet
     - Scalar, set to 1 to suppress printed output. Default = 0.

   * - ctl.on_error
     - String, what happens when no model can be fitted, or when a setting,
       a missing value or the columns of *y* are refused.

       ============ =====================================================================
       ``"stop"``   Print the reason and end the program. (Default)
       ``"return"`` Return the result with *result.status* and
                    *result.status_message* set, so that a loop over many
                    series can continue.
       ============ =====================================================================

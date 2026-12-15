.. list-table::
   :widths: auto

   * - ctl.model
     - String, the error (``A``, ``M``), the trend (``N``, ``A``, ``Ad``) and
       the season (``N``, ``A``, ``M``) of the model, such as ``"AAdN"``. A
       ``Z`` in any place lets the search choose that part. See the *model*
       keyword of :func:`etsFit`. Default = ``"ZZZ"``.

   * - ctl.period
     - Scalar, seasonal period, a whole number of at least 1. Use 1 for non-seasonal series. A model with a season needs a period from 2 to 24. Default = 1.

   * - ctl.max_iters
     - Scalar, maximum iterations of each Nelder-Mead run, a whole number of at least 1. The fit restarts from its best point until a run no longer improves the likelihood, so the total can exceed this. Default = 2000.

   * - ctl.tol
     - Scalar, relative convergence tolerance, a number above 0: a run stops when the objective values in the simplex agree to *tol* times (1 + \|objective\|). When the model is searched for, the second search uses 1e-12, or *tol* if it is smaller. Default = 1e-8.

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

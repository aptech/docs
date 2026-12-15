.. list-table::
   :widths: auto

   * - ctl.max_p
     - Scalar, maximum AR order for :func:`autoArima`. Default = 5.

   * - ctl.max_q
     - Scalar, maximum MA order for :func:`autoArima`. Default = 5.

   * - ctl.max_d
     - Scalar, maximum regular differencing order for :func:`autoArima`. Default = 2.

   * - ctl.max_sp
     - Scalar, maximum seasonal AR order. Default = 2.

   * - ctl.max_sq
     - Scalar, maximum seasonal MA order. Default = 2.

   * - ctl.max_sd
     - Scalar, maximum seasonal differencing order. Default = 1.

   * - ctl.max_order
     - Scalar, maximum total candidate order (p+q+P+Q). The fixed starting models of the stepwise search can exceed it. Default = 5.

   * - ctl.ic
     - String, information criterion for :func:`autoArima`.

       =========== =======================================
       ``"aicc"``  Corrected Akaike. (Default)
       ``"aic"``   Akaike.
       ``"bic"``   Bayesian (Schwarz).
       =========== =======================================

   * - ctl.stepwise
     - Scalar, search strategy for :func:`autoArima`.

       === ======================================================
       1   Stepwise search (faster, recommended). (Default)
       0   Exhaustive search over every candidate within the order limits (slower).
       === ======================================================

   * - ctl.method
     - String, estimation method.

       ============== ====================================================
       ``"css-ml"``   CSS for starting values, then ML refinement. (Default)
       ``"ml"``       Maximum likelihood only.
       ============== ====================================================

       Matching is case-insensitive. These are the only accepted values.

   * - ctl.include
     - String, deterministic terms.

       ============ =====================================================================
       ``"auto"``   Automatic deterministic-term handling. (Default)
       ``"mean"``   Include a constant in :func:`arimaFit`.
       ``"drift"``  Include a constant in :func:`arimaFit`.
       ``"none"``   Suppress deterministic terms in :func:`arimaFit`.
       ============ =====================================================================

       :func:`autoArima` requires ``"auto"``. For :func:`arimaFit`, ``"auto"``
       includes a mean only when d=D=0 and otherwise includes no deterministic
       term. ``"mean"`` and ``"drift"`` both include the constant: it is a
       mean when the model has no differencing and a drift when it has any.
       A model with two or more differences in total has no constant to
       estimate, so :func:`arimaFit` refuses ``"mean"`` and ``"drift"`` there.

   * - ctl.level
     - Scalar or ascending vector, central masses of the coefficient bands *result.coef_bands*. Default = 0.95.

   * - ctl.quiet
     - Scalar, output control. Set to 1 to suppress printed output. Default = 0.

   * - ctl.on_error
     - String, what happens when no model can be fitted or an input is
       refused.

       ============ =====================================================================
       ``"stop"``   Print the reason and end the program. (Default)
       ``"return"`` Return the result with *result.status* and
                    *result.status_message* set, so that a loop over many
                    series can continue. No warning or refusal message is
                    printed, not even the warning for a fit that did not
                    converge; the summary still prints unless
                    *ctl.quiet* is 1.
       ============ =====================================================================

   * - ctl.max_iters
     - Scalar, maximum optimizer iterations, a whole number of at least 1. Default = 1000.

   * - ctl.tol
     - Scalar, convergence tolerance, a number above 0. Default = 1e-8.

   * - ctl.lambda
     - Scalar, Box-Cox transformation setting. ``-999`` disables the
       transformation (default), a missing value selects lambda by profile
       likelihood, and any other scalar fixes lambda at that value.

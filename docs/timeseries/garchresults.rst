garchResults
============

Purpose
-------
Print the summary of a fitted GARCH, GJR-GARCH or EGARCH model again.

Format
------

.. function:: garchResults(result)

   :param result: a fit returned by :func:`garchFit`.
   :type result: struct

Examples
--------

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/dmbp.csv");
    dm = loadd(fname, "return_pct");

    // Fit without the summary, use a result, then print the summary
    struct garchResult fit;
    fit = garchFit(dm, garch=1, arch=1, quiet=1);
    print "Persistence: " fit.persistence;
    garchResults(fit);

::

    Persistence:       0.95910770
    GARCH(1,1): return_pct
    ================================================================================
    Mean:                       Constant    Observations:                      1,974
    Errors:                       Normal    Persistence:                      0.9591
    Log-likelihood:             -1106.61    Std. errors:                      Robust
    AIC:                         2221.22    BIC:                             2243.57

              Coef.  Std. err.      z  p-value  Lower 95%  Upper 95%
    ----------------------------------------------------------------
    mu      -0.0062     0.0092  -0.67    0.501    -0.0242     0.0118
    omega    0.0108     0.0065   1.66    0.097    -0.0020     0.0235
    alpha1   0.1531     0.0535   2.86    0.004     0.0482     0.2581
    beta1    0.8060     0.0725  11.12  < 0.001     0.6640     0.9480

Remarks
-------

The summary is the one :func:`garchFit` prints when *quiet* is 0. Its lines:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Line
     - Contents
   * - Title
     - The model with its GARCH and ARCH orders, then the series name when the
       data have one. GJR-GARCH(1,1,1) and EGARCH(1,1,1) give the GARCH,
       leverage and ARCH orders.
   * - Mean, Errors
     - A constant or zero mean, with the order of any AR terms, and the error
       distribution. Regressors appear as rows of the table.
   * - Observations
     - The number of observations in the likelihood.
   * - Persistence
     - *alpha* + *beta* (plus *gamma*/2 for GJR), or absolute *beta* for
       EGARCH. ``(limit)`` marks a value within 1e-6 of 1.
   * - Log-likelihood, AIC, BIC
     - Fit statistics; see *result.aic* and *result.bic* on the
       :func:`garchFit` page.
   * - Std. errors
     - ``Robust``, or ``None`` when the fit has no standard errors. The table
       then shows the estimates alone.
   * - Parameter table
     - Estimate, robust standard error, *z* (their ratio), p-value and limits
       from the normal distribution. *result.parameter_table* has the same
       numbers in full precision and the Hessian standard errors, and
       *result.se_opg* the outer-product-of-gradients ones.
   * - Lines below the table
     - Printed only when needed: why there are no standard errors, or a warning
       (fewer than 100 observations, AR part not stationary, persistence at 1,
       *df* at its upper bound,
       a sharp corner in an EGARCH likelihood, or no convergence).

The start-up rule, the optimizer's path, its iteration counts and gradient norm
are fields of the result: *init_policy*, *optimizer_path*, *termination_reason*,
*iterations*, *function_evaluations* and *projected_gradient_norm*.

A fit that did not converge (status 2) ends with a warning that the
estimates are the best finite run and have no standard errors. For a fit
refused with ``on_error="return"``, :func:`garchResults` prints
``GARCH Family Model: no fit`` and the message, for example:

::

    GARCH Family Model: no fit
    garchFit: the series has 10 observations; this model needs at least 20 (5 per estimated parameter, 4 parameters).

Library
-------
timeseries

Source
------
garch.src

.. seealso:: Functions :func:`garchFit`, :func:`garchDiagnostics`

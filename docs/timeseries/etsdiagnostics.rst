etsDiagnostics
==============

Purpose
-------
Compute residual diagnostics for a fitted ETS model.

Format
------

.. function:: dres = etsDiagnostics(result)

   :param result: An instance of an :class:`etsResult` structure returned by :func:`etsFit` or :func:`autoEts`.
   :type result: struct

   :return dres: An ``arimaDiagResult`` structure containing:

       .. list-table::
          :widths: auto

          * - dres.lb_stat
            - Scalar, Ljung-Box Q statistic for residual autocorrelation.
          * - dres.lb_p_value
            - Scalar, approximate Ljung-Box p-value from a chi-square distribution on *lb_lags* degrees of freedom.
          * - dres.lb_lags
            - Scalar, number of lags in the Ljung-Box test.
          * - dres.jb_stat
            - Scalar, Jarque-Bera statistic for residual normality.
          * - dres.jb_p_value
            - Scalar, Jarque-Bera p-value from a chi-square distribution on 2 degrees of freedom.
          * - dres.acf
            - Column vector, residual autocorrelations at lags 1 through min(20, *n* - 1), where *n* is the number of residuals. Lag zero is not included.

   :rtype dres: struct

Examples
--------

::

    new;
    library timeseries;

    y = loadd(getGAUSSHome("pkgs/timeseries/examples/data/nile.csv"));
    result = autoEts(y);

    dres = etsDiagnostics(result);
    print dres.lb_stat dres.lb_p_value dres.lb_lags;

Remarks
-------

Use the Ljung-Box output to screen for remaining residual autocorrelation and
the Jarque-Bera output to screen for non-normal residuals.

**Ljung-Box lags.** The test uses 10 lags, or :math:`2m` lags when the fit has a
seasonal period :math:`m > 1` (*result.period*, also when the chosen model has no
season). With *n* residuals it uses at most *n* / 5 lags, rounded to the nearest
whole number, and at least 3.

**Ljung-Box p-value.** The p-value is approximate: no adjustment is made for the
parameters and initial states the model estimated. The statistic and p-value
are missing with fewer than 4 residuals and when every residual is zero.

A fit that was refused (*on_error* set to ``"return"``) has no residuals: the
procedure stops with the reason. Check *result.status* first.

To choose the number of lags, use :func:`ljungBoxTest` on *result.residuals*.

:func:`etsDiagnostics` takes one argument, the :class:`etsResult`; a second one
is refused.

References
----------

Hyndman, R.J. and Athanasopoulos, G. (2021). *Forecasting: Principles and
Practice*, 3rd edition, section 5.4. OTexts.

Library
-------
timeseries

Source
------
arima.src

.. seealso:: Functions :func:`etsResults`, :func:`plotResiduals`, :func:`ljungBoxTest`

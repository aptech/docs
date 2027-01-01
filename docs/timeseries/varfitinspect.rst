varFitInspect
=============

Purpose
-------
Summarize a fitted VAR, VECM or Bayesian VAR: the sample, the lag order, the largest root of the companion matrix and whether the model is stable.

Format
------

.. function:: inspection = varFitInspect(result)
              inspection = varFitInspect(result, name="VAR(4)", details=1)
              inspection = varFitInspect(result, quiet=1)

   :param result: An instance of a :class:`varResult` structure returned by :func:`varFit` or :func:`vecmToVar`, or of a :class:`bvarResult` structure returned by :func:`bvarFit`.
   :type result: struct

   :param name: Optional keyword, title of the printed summary. Default = "Model".
   :type name: string

   :param details: Optional keyword, set to 1 to also print the coefficients in *inspection.coefficients*, one column per equation, and the mean and root mean square of each equation's residuals. Default = 0.
   :type details: scalar

   :param quiet: Optional keyword, set to 1 to suppress printed output. Default = 0.
   :type quiet: scalar

   :return inspection: An instance of a :class:`varFitInspection` structure containing:

       .. include:: include/varfitinspection.rst

   :rtype inspection: struct

Examples
--------

Least-Squares VAR and Bayesian VAR
++++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    // Four quarterly US series, 1960Q1-2019Q4
    data = loadd(getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv"));
    data = data[., "date" "gdp_growth" "inflation" "unemployment" "fed_funds"];
    y = selif(
        data,
        data[., "date"] .>= "1960-01-01" .and data[., "date"] .<= "2019-10-01"
    );

    ols_fit = varFit(y, p=5, quiet=1);
    call varFitInspect(ols_fit, name="VAR(5), least squares");

    // Prior center of each variable's own first lag: 0 for GDP growth,
    // 1 for the other three
    bvar = bvarFit(
        y,
        p=5,
        lag1_prior_mean={ 0, 1, 1, 1 },
        overall_tightness=0.2,
        quiet=1
    );
    call varFitInspect(bvar, name="BVAR(5), Minnesota prior");

The least-squares VAR's summary:

::

    VAR(5), least squares
    ================================================================================
    Sample:                1960Q1-2019Q4    Lags:                                  5
    Observations:                    240    Used after lags:                     235
    Intercept:                       yes    Regressors:                            0
    Trend:                            no
    Coefficients:        21 per equation    Largest root:                     0.9402
    Stable:                          yes

The Bayesian VAR's summary adds the prior settings and the draws:

::

    BVAR(5), Minnesota prior
    ================================================================================
    Sample:                1960Q1-2019Q4    Lags:                                  5
    Observations:                    240    Used after lags:                     235
    Intercept:                       yes    Regressors:                            0
    Coefficients:        21 per equation    Largest root:                     0.9614
    Stable:                          yes    Overall tightness:                   0.2
    Posterior draws:               5,000    Exogenous scale:                       1
    Seed:                             42

    Largest root and stability refer to the posterior-mean coefficients.

The least-squares coefficients and the Bayesian posterior mean both give
stable dynamics. The Bayesian summary describes one coefficient matrix.

Coefficient Table and Residual Summary
++++++++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    data = loadd(getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv"));
    data = data[., "date" "gdp_growth" "inflation" "unemployment" "fed_funds"];
    y = selif(
        data,
        data[., "date"] .>= "1960-01-01" .and data[., "date"] .<= "2019-10-01"
    );

    ols_fit = varFit(y, p=2, quiet=1);
    call varFitInspect(ols_fit, name="VAR(2), least squares", details=1);

The printout:

::

    VAR(2), least squares
    ================================================================================
    Sample:                1960Q1-2019Q4    Lags:                                  2
    Observations:                    240    Used after lags:                     238
    Intercept:                       yes    Regressors:                            0
    Trend:                            no
    Coefficients:         9 per equation    Largest root:                     0.9651
    Stable:                          yes

    OLS coefficients, one column per equation

                      gdp_growth  inflation  unemployment  fed_funds
    ----------------------------------------------------------------
    Constant              1.3875     0.9569        0.2594     0.0085
    gdp_growth(-1)        0.1568    -0.0091       -0.0199     0.0518
    inflation(-1)        -0.1431     0.4786        0.0058    -0.0262
    unemployment(-1)     -1.4559    -0.9221        1.3947    -0.4424
    fed_funds(-1)        -0.0500     0.7207        0.0131     1.0824
    gdp_growth(-2)        0.1526    -0.1200       -0.0187     0.0066
    inflation(-2)        -0.0882     0.1657       -0.0023     0.1078
    unemployment(-2)      1.6837     0.9051       -0.4345     0.4189
    fed_funds(-2)         0.0826    -0.5557        0.0023    -0.1521

    Residuals (descriptive summary)

                    Mean     RMS
    ----------------------------
    gdp_growth    0.0000  2.8813
    inflation     0.0000  1.7771
    unemployment  0.0000  0.2194
    fed_funds     0.0000  0.7953

Each column is one equation: the inflation equation's coefficient on the
first lag of the funds rate is 0.7207.

Check Stability in a Program
++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    data = loadd(getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv"));
    data = data[., "date" "gdp_growth" "inflation" "unemployment" "fed_funds"];
    y = selif(
        data,
        data[., "date"] .>= "1960-01-01" .and data[., "date"] .<= "2019-10-01"
    );

    bvar = bvarFit(
        y,
        p=5,
        lag1_prior_mean={ 0, 1, 1, 1 },
        overall_tightness=0.2,
        quiet=1
    );

    // Nothing printed; read the result instead
    inspection = varFitInspect(bvar, quiet=1);
    if inspection.is_stationary;
        print "Stable, largest root " $+ sprintf("%.4f", inspection.max_eigenvalue);
    else;
        print "Not stable, largest root " $+ sprintf("%.4f", inspection.max_eigenvalue);
    endif;
    print inspection.stability_label;

The printout:

::

    Stable, largest root 0.9614
    Stability of posterior-mean coefficient matrix only (not every draw)

VECM Written as a VAR
+++++++++++++++++++++

::

    new;
    library timeseries;

    // Canadian employment, productivity, real wage and unemployment, 1980Q1-2000Q4
    y = loadd(getGAUSSHome("pkgs/timeseries/examples/data/canada.csv"));
    vr = vecmFit(y, 1, p=2, det_case=3, quiet=1);
    var_result = vecmToVar(vr);

    inspection = varFitInspect(var_result, name="VECM, rank 1, as a VAR(2) in levels");
    print inspection.coefficient_label;

The printout:

::

    VECM, rank 1, as a VAR(2) in levels
    ================================================================================
    Sample:                    rows 1-84    Lags:                                  2
    Observations:                     84    Used after lags:                      82
    Intercept:                       yes    Regressors:                            0
    Trend:                            no
    Coefficients:         9 per equation    Largest root:                     1.0000
    Stable:                           no

    VECM coefficients written as a VAR in levels

With one cointegrating relation among four variables, the VAR in levels has
unit roots, so it is not stable.

Remarks
-------

**What is reported.** varFitInspect reads the fit; it estimates nothing.
The summary gives the sample (row numbers when the data are not dated), the
lag order, the number of observations before and after the lags, whether
the model has an intercept, the number of regressors (*xreg*), the number of
coefficients per equation, the largest root and whether the model is
stable. For a :func:`varFit` or :func:`vecmToVar` result it also shows
whether the model has a trend; for a :func:`bvarFit` result, the overall tightness, the number of
posterior draws, the exogenous scale and the seed. The structure is returned
whether or not anything is printed.

**Stability.** The autoregressive dynamics are stable when every eigenvalue
of the companion matrix has modulus below 1 (Lutkepohl 2005, section 2.1.1).
With a trend or external regressors, forecasts can still follow a changing
path. See :func:`varCompanion`.

*inspection.max_eigenvalue* is the largest modulus. To allow for rounding
near a unit root, GAUSS sets *inspection.is_stationary* to 1 only when this
value is below :math:`1 - 10^{-10}`. A root of 0.99998 and a root of 1.00002
both print as 1.0000. Use the flag to distinguish them. For :func:`varFit`
and :func:`vecmToVar`, the inspection copies the root and flag from the fit.

**VECM written as a VAR.** For :func:`vecmToVar`, the coefficient table and
stability flag describe the VECM written as a VAR in levels. When the
cointegrating rank is less than the number of variables, the levels VAR
has at least one unit root. Other roots can have larger moduli.

**Bayesian VAR fits.** The coefficient table and *inspection.coefficients*
use *result.b_post*, the exact posterior mean. *result.b_mean* contains
the same values. Changing the seed leaves both fields unchanged. Averaging
a finite sample of *result.b_draws* can give a different answer.

The fitted values and residuals also use *result.b_post*. varFitInspect
computes the root and flag from *result.companion_mean*. These describe
the posterior mean alone. Individual draws can be unstable even when
the posterior mean gives stable dynamics.

**Residual summary.** With *details* = 1, varFitInspect prints each
equation's residual mean and root mean square (the square root of the sum
of squared residuals divided by T-p). It is descriptive only;
:func:`varDiagnostics` tests the residuals of a least-squares VAR.

**Other results.** varFitInspect takes the results of :func:`varFit`,
:func:`vecmToVar` and :func:`bvarFit`. Other result structures, such as
those of :func:`bvarSvFit` and :func:`vecmFit`, stop with an error. Every
error message starts with "varFitInspect:".

References
----------

- Lutkepohl, H. (2005). *New Introduction to Multiple Time Series Analysis*. Springer.

Library
-------
timeseries

Source
------
forecast_compare.src

.. seealso:: Functions :func:`varFit`, :func:`bvarFit`, :func:`vecmToVar`, :func:`varCompanion`, :func:`varDiagnostics`

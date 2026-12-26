chowForecastTest
================

Purpose
-------
Test whether a linear regression fitted through a chosen cutoff still
describes the observations that follow. The Chow forecast test evaluates
all regression coefficients jointly, including the intercept when fitted.

Format
------

.. function:: result = chowForecastTest(y, x, train_end=83)
              result = chowForecastTest(data, "inflation ~ unemployment", train_end="1979-Q4")
              result = chowForecastTest(y, x, train_end=83, const=0, alpha=0.01)

   :param y: One response series. For a formula, pass the dataframe containing the response and predictors as the first argument.
   :type y: Nx1 vector or dataframe

   :param x: One or more predictors in the same row order as *y*, or an additive formula such as ``"inflation ~ unemployment + gdp_growth"``.
   :type x: matrix, dataframe or string

   :param train_end: Required inclusive end of the estimation sample. Use a one-based row number for undated data and a date string for dated data. All later rows form the forecast sample.
   :type train_end: scalar or string

   :param const: Optional keyword. Include an intercept (1) or omit it (0). A trailing ``- 1`` in the formula also omits it. Default = 1.
   :type const: scalar

   :param missing: Optional keyword. ``"error"`` stops on a missing response or predictor. ``"drop"`` removes incomplete rows separately in each sample after the split. Default = ``"error"``.
   :type missing: string

   :param alpha: Optional keyword. Significance level strictly between 0 and 1. Default = 0.05.
   :type alpha: scalar

   :param quiet: Optional keyword. Set to 1 to suppress the report. Default = 0.
   :type quiet: scalar

   :param on_error: Optional keyword. ``"stop"`` stops with a diagnostic. Use ``"return"`` to receive a failure result silently and check ``result.status``. Default = ``"stop"``.
   :type on_error: string

   :return result: A :ref:`chowForecastResult <tsmt-chowforecast-result>` structure.
   :rtype result: struct

Examples
--------

Does the US inflation equation estimated through 1979Q4 hold over the
next 17 quarters? Supply observed inflation and unemployment in both periods.

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + inflation + unemployment");
    data = data[1:100, .];

    result = chowForecastTest(data, "inflation ~ unemployment", train_end="1979-Q4");

The report gives the sample split and the joint test.

::

    Chow forecast test for inflation
    Estimation sample 1959Q2 to 1979Q4 (83 observations)
    Forecast sample 1980Q1 to 1984Q1 (17 observations)
    H0: All regression coefficients are stable over the forecast sample.
    F(17, 81) = 1.900029    p-value = 0.029501
    Critical value = 1.750381
    Reject stability at 5%.

The p-value is below 0.05 and above 0.01. At 5% there is evidence against
using the pre-1980 equation unchanged. At 1% the test would not reject.
The result alone cannot tell whether the intercept, the unemployment slope
or both changed. Use :func:`plotCoefPaths` to examine their estimates over time.

Remarks
-------

**Cutoff.** Choose the cutoff before examining the test results. As in
:func:`forecastEval`, a partial date denotes the first day of the period.
For example, ``"1979"`` means January 1 and both ``"1979-Q4"`` and
``"1979-10"`` mean October 1. Training includes all dates on or before
that day. For data dated at quarter end, use ``"1979-12-31"`` to include
the fourth quarter. Dropping an incomplete cutoff row leaves the split unchanged.

**Inputs.** Supply real numeric series in time order with unique coefficient
names. Each dataframe may contain one strictly increasing date column
without missing dates. Dates must match if both inputs have them. The
date column is excluded from the regression.

**Test statistic.** Let n and m be the usable estimation and forecast
counts, and K the number of coefficients including any intercept.
Let ``RSS_train`` be the residual sum of squares from fitting the estimation
sample and ``RSS_all`` the residual sum of squares from fitting one regression
to both samples together. Divide the increase per forecast observation by
the training residual variance.

.. code-block:: text

    F = ((RSS_all - RSS_train) / m) / (RSS_train / (n - K))

Under the null of stable coefficients, with fixed predictors and independent
normal errors of constant variance, F has m and n − K degrees of freedom.
Large values count against stability. A change in error variance or serial
correlation can also affect the result.

The estimation design must have full column rank, n must exceed K and the
estimation residual variance must be positive. One usable forecast row
is sufficient. The procedure fails if the statistic is undefined.

.. _tsmt-chowforecast-result:

chowForecastResult
++++++++++++++++++

.. list-table::
   :widths: auto

   * - f_stat, p_value
     - F statistic and its upper-tail probability.
   * - df1, df2
     - Numerator and denominator degrees of freedom, m and n − K.
   * - crit_value, alpha
     - Upper-tail F critical value and significance level.
   * - reject
     - 1 if the unrounded p-value is strictly less than alpha, 0 otherwise.
   * - n_train, n_forecast
     - Usable row counts in the estimation and forecast samples.
   * - train_end
     - Original one-based row number of the last training row, even when a date string was supplied or that row was dropped.
   * - dates, freq
     - Original dates and inferred frequency. Dates are empty for undated data. The frequency string is empty when unknown.
   * - series_name, coefficient_names
     - Response name and Kx1 string array of coefficient names. ``Constant`` comes first when included. Unnamed series use ``Y1`` and ``X1``, ``X2``, and so on.
   * - const, missing
     - Intercept setting and missing-value policy used.
   * - status, status_message
     - On success, ``status`` is 0 and ``status_message`` is empty. If the test fails with ``on_error="return"``, ``status`` is 4. Read ``status_message`` for the cause and disregard all numerical results, including any reported p-value.

References
----------

Chow, G. C. (1960). "Tests of Equality Between Sets of Coefficients in Two
Linear Regressions." *Econometrica*, 28(3), 591–605.

Library
-------
timeseries

Source
------
stability.src

.. seealso:: Functions :func:`rollingOls`, :func:`plotCoefPaths`, :func:`forecastEval`

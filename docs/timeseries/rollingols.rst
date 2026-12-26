rollingOls
==========

Purpose
-------
Estimate a linear regression repeatedly to see how its coefficients change
over time. Use a moving window of fixed length or expand the sample from
either end. Each window has its own estimates, standard errors and confidence
intervals.

Format
------

.. function:: fit = rollingOls(y, x, window_size=40)
              fit = rollingOls(data, "inflation ~ unemployment", window_size=40)
              fit = rollingOls(y, x, window_size=40, window="expanding", step=4, cov="HC0")

   :param y: One response series. For a formula, pass the dataframe containing the response and predictors as the first argument.
   :type y: Nx1 vector or dataframe

   :param x: One or more predictors in the same row order as *y*, or an additive formula such as ``"inflation ~ unemployment + gdp_growth"``.
   :type x: matrix, dataframe or string

   :param window_size: Required number of original rows in the initial window. A positive integer no greater than N.
   :type window_size: scalar

   :param window: Optional keyword. ``"rolling"`` moves both ends, ``"expanding"`` holds the first row fixed and ``"backward"`` holds the last row fixed. Default = ``"rolling"``.
   :type window: string

   :param step: Optional keyword. Positive integer number of original rows to move at each step. Default = 1.
   :type step: scalar

   :param const: Optional keyword. Include an intercept (1) or omit it (0). A trailing ``- 1`` in the formula also omits it. Default = 1.
   :type const: scalar

   :param missing: Optional keyword. ``"error"`` stops on a missing response or predictor, ``"skip"`` skips each affected window and ``"drop"`` removes incomplete rows within each window. Default = ``"error"``.
   :type missing: string

   :param min_obs: Optional keyword. Minimum number of complete rows needed for a fit. An integer from K + 1 to N, where K counts all coefficients including any intercept. Default = K + 1.
   :type min_obs: scalar

   :param cov: Optional keyword. ``"iid"`` uses classical standard errors and Student's t distribution. ``"HC0"`` uses heteroskedasticity-robust standard errors without a small-sample correction and normal critical values. Default = ``"iid"``.
   :type cov: string

   :param level: Optional keyword. Central confidence level or strictly increasing levels between 0 and 1, for example ``{ 0.80, 0.95 }``. Default = 0.95.
   :type level: scalar or vector

   :param quiet: Optional keyword. Set to 1 to suppress the summary and warnings. Default = 0.
   :type quiet: scalar

   :param on_error: Optional keyword. ``"stop"`` stops with a diagnostic. Use ``"return"`` to receive a failure result silently and check ``fit.status``. Default = ``"stop"``.
   :type on_error: string

   :return fit: A :ref:`rollingOlsResult <tsmt-rollingols-result>` structure.
   :rtype fit: struct

Examples
--------

How did the relationship between inflation and unemployment change?
Fit ten years of quarterly US data at a time, moving forward one quarter
between estimates.

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + inflation + unemployment");
    data = data[1:100, .];

    fit = rollingOls(data, "inflation ~ unemployment", window_size=40);

The summary covers the 61 usable windows.

::

    Rolling OLS for inflation
    Sample 1959Q2 to 1984Q1 (100 observations)
    Window rolling, size 40, step 1
    Windows 61, skipped 0
    Standard errors iid
    Coefficient                First          Last          Mean           Min           Max

    Constant                 7.33351        21.186       8.26794       1.28019        21.186
    unemployment             -1.0594      -1.77979     -0.471506      -1.77979      0.830237

In the first window (1959Q2 through 1969Q1), a one percentage point increase
in unemployment was associated with a decrease of about 1.06 percentage
points in annualized inflation. The last slope was about −1.78. The positive maximum
shows that comparing just the two endpoints would miss a change of sign.
Use ``fit.b[., "unemployment"]`` for the full series at stored precision.

Remarks
-------

**Inputs.** Supply real numeric series in time order. Either dataframe can
include one strictly increasing date column without missing dates. If both
have dates, they must agree. The date column labels observations and is
excluded from the regression. Coefficient names must be unique.

**Window dates.** For 10 rows, ``window_size=4`` and ``step=3``, the
following table gives the inclusive row numbers in result order.

.. list-table::
   :header-rows: 1
   :widths: auto

   * - Window
     - First fit
     - Second fit
     - Third fit
   * - rolling
     - 1–4
     - 4–7
     - 7–10
   * - expanding
     - 1–4
     - 1–7
     - 1–10
   * - backward
     - 1–10
     - 4–10
     - 7–10

Backward windows start with the final rows and grow toward the beginning.
Results always appear in chronological order. Only full steps count.
An expanding or backward window can start below ``min_obs`` and grow
large enough for estimation in later steps.
Dropping rows leaves the original bounds and dates in place.

**Skipped windows.** A window with too few complete rows or a singular
design keeps its place. Its estimates and observation count are missing.
One warning summarizes the skips. The summary uses successful fits only
and prints up to six significant digits. If all windows are skipped,
the procedure fails. A full-rank
perfect fit retains the coefficients and zero residual variance. A zero
standard error leaves the corresponding statistic, p-value and interval missing.

**Inference.** For a window with n usable rows, the classical t statistic
has n − K degrees of freedom under the normal linear model. HC0 allows
unequal error variances. Neither option corrects for serial correlation.
Adjacent windows often share observations. The intervals apply to individual
coefficients in individual windows. To test the whole equation over a
prespecified forecast period, use :func:`chowForecastTest`.

.. _tsmt-rollingols-result:

rollingOlsResult
++++++++++++++++

W is the number of scheduled windows. Each named dataframe uses the
coefficient order in ``fit.coefficient_names``.

.. list-table::
   :widths: auto

   * - b, se
     - WxK dataframes of coefficient estimates and standard errors.
   * - statistic, p_value
     - WxK dataframes of t or z statistics for zero coefficients and their two-sided p-values.
   * - bands
     - One band structure per confidence level. Each stores ``level``, the quantile probabilities ``q_lower`` and ``q_upper`` at (1 − level)/2 and (1 + level)/2, and WxK dataframes ``lower`` and ``upper`` of confidence limits.
   * - r_squared, r_squared_adj
     - Wx1 vectors of R-squared and adjusted R-squared. The total sum of squares is centered with an intercept and uncentered otherwise. Undefined values are missing.
   * - sigma2, n_obs
     - Wx1 vectors of residual variance (residual sum of squares divided by n − K) and usable row count.
   * - window_start, window_end
     - Wx1 vectors of inclusive, one-based row numbers in the original sample.
   * - fit_dates
     - Wx1 end dates for rolling and expanding windows, or start dates for backward windows. Empty for undated data.
   * - window_status
     - Wx1 dataframe with ``ok``, ``too_few_obs``, ``missing_data`` or ``singular`` for each window.
   * - series_name, coefficient_names
     - Response name and Kx1 string array of coefficient names. ``Constant`` comes first when included. Unnamed series use ``Y1`` and ``X1``, ``X2``, and so on.
   * - dates, freq
     - Original dates and inferred frequency. Dates are empty for undated data. The frequency string is empty when unknown.
   * - n_total, n_windows, n_skipped
     - Original row count, scheduled window count and skipped window count.
   * - window_size, window, step, const, missing, min_obs, cov, level
     - Settings used, with the confidence levels in a column vector.
   * - status, status_message
     - 0 for success, including partial results, or 4 for failure. The message contains any warning or failure diagnostic.

Library
-------
timeseries

Source
------
stability.src

.. seealso:: Functions :func:`plotCoefPaths`, :func:`chowForecastTest`, :func:`forecastEval`

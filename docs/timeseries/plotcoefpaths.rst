plotCoefPaths
=============

Purpose
-------
Plot coefficient estimates from :func:`rollingOls` against the dates or
row numbers of their windows. Each selected coefficient has its own panel.

Format
------

.. function:: plotCoefPaths(result)
              plotCoefPaths(result, vars="unemployment")
              plotCoefPaths(result, vars={ 2, 1 }, bands=0)

   :param result: A successful :ref:`rollingOlsResult <tsmt-rollingols-result>` from :func:`rollingOls`.
   :type result: struct

   :param vars: Optional keyword. Coefficient names as stored in ``result.coefficient_names``, or one-based column numbers in ``result.b``. Give each coefficient once, in display order. Default = all coefficients, including ``Constant`` when fitted.
   :type vars: string, string array, scalar or vector

   :param bands: Optional keyword. Show all stored pointwise confidence bands (1) or just the estimates (0). Default = 1.
   :type bands: scalar

Examples
--------

Follow the unemployment slope in successive ten-year regressions of US
inflation on unemployment. Show both 80% and 95% confidence intervals.

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + inflation + unemployment");
    data = data[1:100, .];

    fit = rollingOls(
        data,
        "inflation ~ unemployment",
        window_size=40,
        level={ 0.80, 0.95 },
        quiet=1
    );
    plotCoefPaths(fit, vars="unemployment");

The line starts at −1.0594 in 1969Q1, reaches 0.830237 in 1975Q1 and
ends at −1.77979 in 1984Q1. Each date marks the **last quarter** of a
40-quarter window. The darker inner region shows the 80% interval.
The lighter outer region extends to the 95% limits.

The 95% interval in the first window runs from −1.3661 to −0.7527.
It excludes zero for that window. Adjacent estimates share 39 observations,
so counting crossings of zero cannot establish when the relationship changed.
Use :func:`chowForecastTest` to test stability over a period chosen in advance.

Remarks
-------

The procedure opens a graph window and returns no value. It reads the stored
estimates and limits without refitting the regression. To change the levels,
set ``level`` in :func:`rollingOls`. For the fit above,
``plotCoefPaths(fit, vars={ 2, 1 }, bands=0)`` displays the unemployment
slope first and the intercept second, with no shading.

- Rolling and expanding windows use the end date. Backward windows use
  the start date. Dated axes show years and fractions of a year. Undated
  axes show original row numbers.
- Skipped windows break both the line and the shading. An isolated estimate
  appears as a short horizontal mark. Missing confidence limits leave a
  gap in the shading.
- For very small coefficients, multiply the axis reading by the unit shown
  on the vertical axis. For overlapping perfect fits with a single stable
  slope, the intercept panel can show a wider scale and label the stored
  range so that rounding noise near zero does not look like a trend.
  The values in ``result.b`` are unchanged.

An unsuccessful fit, an unknown or repeated coefficient, an invalid index
or a value of *bands* other than 0 or 1 stops the call with a diagnostic.

Library
-------
timeseries

Source
------
stability.src

.. seealso:: Functions :func:`rollingOls`, :func:`chowForecastTest`, :func:`plotSave`

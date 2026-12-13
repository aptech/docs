arimaFcScore
============

Purpose
-------
Score an ARIMA forecast against the values that occurred: RMSE, MASE and sMAPE.

Format
------

.. function:: sc = arimaFcScore(result, fc, actual)
              sc = arimaFcScore(result, fc, actual, period=12)

   :param result: the fit that made the forecast, from :func:`arimaFit` or
                  :func:`autoArima`. Its data, *result.y*, is the training
                  series that scales MASE.
   :type result: struct

   :param fc: the forecast from :func:`arimaForecast`.
   :type fc: struct

   :param actual: the values that occurred, one for each forecast period.
   :type actual: hx1 vector

   :param period: Optional keyword, the seasonal lag of the MASE denominator,
                  for example 12 for monthly or 4 for quarterly data. Default
                  = 1. It must be shorter than the training series.
   :type period: positive integer scalar

   :return sc: A :class:`scoreResult` structure with *rmse*, *mase*, *smape*
               and *n_obs*, the number of periods scored.
   :rtype sc: struct

Method
------

A period is scored when both its actual value and its forecast are present;
*sc.n_obs* counts these periods, *n* in the formulas. With :math:`e_t = y_t - \hat y_t` over those
periods and :math:`x_1, \ldots, x_T` the training series *result.y*,

.. math::

   \text{RMSE} = \sqrt{\frac{1}{n} \sum e_t^2},
   \qquad
   \text{MASE} = \frac{\frac{1}{n} \sum |e_t|}
                      {\frac{1}{T-s} \sum_{t=s+1}^{T} |x_t - x_{t-s}|},

.. math::

   \text{sMAPE} = \frac{200}{n} \sum \frac{|e_t|}{|y_t| + |\hat y_t|},

with *s* the value of *period*. A period with
:math:`|y_t| + |\hat y_t| = 0` adds 0 to sMAPE. MASE below 1 means a mean
absolute error smaller than that of repeating the value *s* periods earlier,
measured inside the training sample. MASE is missing when the training series
has a missing value, or when it never changes at lag *s* and the forecast
errors are not all zero. If no period can be scored, *n_obs* is 0 and the three
scores are missing.

The scores are always printed.

Example
-------

Fit ARIMA(1,1,1) to the first 90 years of the Nile series and score its
forecasts of the last 10:

::

    new;
    library timeseries;

    data = loadd(getGAUSSHome("pkgs/timeseries/examples/data/nile.csv"), "Flow");

    // Fit on the first 90 years and hold out the last 10.
    train = data[1:90, .];
    actual = data[91:100, .];

    struct arimaResult fit;
    fit = arimaFit(train, 1, 1, 1, quiet=1);

    struct forecastResult fc;
    fc = arimaForecast(fit, 10);

    struct scoreResult sc;
    sc = arimaFcScore(fit, fc, actual);

::

    ================================================================================
    Forecast Scores
    ================================================================================
      Dates used: 10
      RMSE:    142.7310
      MASE:      0.8917
      sMAPE:    13.4426
    ================================================================================

The MASE of 0.89 says that the mean absolute error over the 10 held-out years
is 89% of the mean absolute year-to-year change in the training sample.

Library
-------
timeseries

Source
------
arima.src

.. seealso:: Functions :func:`arimaCompare`, :func:`fcScore`, :func:`arimaForecast`

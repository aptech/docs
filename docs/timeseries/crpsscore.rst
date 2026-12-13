crpsScore
=========

Purpose
-------
Mean continuous ranked probability score (CRPS) of normal forecasts, given by their means and standard errors. Lower is better.

Format
------

.. function:: score = crpsScore(actual, forecast_mean, forecast_se)

   :param actual: realized values.
   :type actual: Nx1 vector

   :param forecast_mean: forecast means.
   :type forecast_mean: Nx1 vector

   :param forecast_se: forecast standard errors. A standard error of 0 scores the absolute error.
   :type forecast_se: Nx1 vector

   :return score: mean CRPS over the *N* forecasts.
   :rtype score: scalar

Examples
--------

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));

    // Hold out the last 12 quarters.
    h = 12;
    n_train = rows(data) - h;
    actual = asMatrix(data[n_train+1:rows(data), "inflation"]);

    fit = varFit(data[1:n_train, .], p=4, quiet=1);
    fc = varForecast(fit, h, quiet=1);

    // Column 2 is inflation.
    score = crpsScore(actual, fc.forecasts[., 2], fc.se[., 2]);
    print "Mean CRPS:" score;

    // Draws from the same normal forecasts: one row per draw, one column per
    // quarter.
    rndseed 42;
    n_draws = 20000;
    draws = asMatrix(fc.forecasts[., 2])' + rndn(n_draws, h) .* asMatrix(fc.se[., 2])';

    crps = crpsEnsemble(draws, actual);
    print "Mean CRPS from draws:" meanc(crps);

    ls = logScoreEnsemble(draws, actual);
    ls_gaussian = logScoreEnsemble(draws, actual, method="gaussian");
    print "Mean log score, kernel density:" meanc(ls);
    print "Mean log score, normal density:" meanc(ls_gaussian);

The first line of output is:

::

    Mean CRPS:      0.82462248

Remarks
-------

The CRPS measures the distance between the whole forecast distribution and the
value that occurred, in the units of the data. It is small when the forecast is
both close to the outcome and appropriately sure of it. For a forecast with no
spread it is the absolute error.

``crpsScore`` returns one number, the average. For a score of each date, or for
forecasts given as draws, use :func:`crpsEnsemble`.

The three inputs must be free of missing values (a NaN counts as one) and
infinite values, and a standard error must not be negative; such a value stops
``crpsScore`` with a message naming the input and the row. Drop those dates before
the call.

Model
-----

For a normal forecast with mean :math:`\mu` and standard deviation
:math:`\sigma`, with :math:`z = (y - \mu)/\sigma`,

.. math::

   \text{CRPS} = \sigma \left( z\,(2\Phi(z) - 1) + 2\varphi(z) - \frac{1}{\sqrt{\pi}} \right),

where :math:`\Phi` and :math:`\varphi` are the standard normal distribution and
density functions (Gneiting & Raftery 2007).

References
----------

- Gneiting, T. and A.E. Raftery (2007). "Strictly proper scoring rules, prediction, and estimation." *Journal of the American Statistical Association*, 102(477), 359-378.

Library
-------
timeseries

Source
------
arima.src

.. seealso:: Functions :func:`crpsEnsemble`, :func:`logScoreEnsemble`, :func:`fcScore`

crpsEnsemble
============

Purpose
-------
Continuous ranked probability score (CRPS) of each forecast given as draws. Lower is better.

Format
------

.. function:: crps = crpsEnsemble(draws, actual)

   :param draws: forecast draws, one column for each forecast, at least two draws. The columns do not need to be sorted.
   :type draws: (n_draws)xN matrix

   :param actual: realized values.
   :type actual: Nx1 vector

   :return crps: CRPS of each forecast.
   :rtype crps: Nx1 vector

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

The first two lines of output are:

::

    Mean CRPS:      0.82462248
    Mean CRPS from draws:      0.82669898

Remarks
-------

The score is computed from the empirical distribution of the draws, so it
needs no assumption about its shape. With draws from a normal forecast it
approaches the value of :func:`crpsScore` as the number of draws grows, as in
the example.

Missing values are not accepted; drop those forecasts before the call. Average
the vector for a summary score, or pass two vectors of scores to
:func:`dmTest` to test whether two sets of forecasts differ.

Model
-----

With draws :math:`x_1, \ldots, x_S` and outcome :math:`y`,

.. math::

   \text{CRPS} = \frac{1}{S} \sum_{s=1}^{S} |x_s - y| - \frac{1}{2S^2} \sum_{s=1}^{S} \sum_{r=1}^{S} |x_s - x_r|

(Gneiting & Raftery 2007).

References
----------

- Gneiting, T. and A.E. Raftery (2007). "Strictly proper scoring rules, prediction, and estimation." *Journal of the American Statistical Association*, 102(477), 359-378.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`crpsScore`, :func:`logScoreEnsemble`, :func:`pitTest`, :func:`dmTest`

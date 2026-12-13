logScoreEnsemble
================

Purpose
-------
Log score of each forecast given as draws: minus the log predictive density at the value that occurred. Lower is better.

Format
------

.. function:: ls = logScoreEnsemble(draws, actual)
              ls = logScoreEnsemble(draws, actual, method="gaussian")

   :param draws: forecast draws, one column for each forecast, at least two draws. The columns do not need to be sorted.
   :type draws: (n_draws)xN matrix

   :param actual: realized values.
   :type actual: Nx1 vector

   :param method: Optional keyword, how the density is estimated from the draws: ``"kde"`` (default, a Gaussian kernel density) or ``"gaussian"`` (a normal density with the mean and variance of the draws).
   :type method: string

   :return ls: log score of each forecast.
   :rtype ls: Nx1 vector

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

The last two lines of output are:

::

    Mean log score, kernel density:       1.9854465
    Mean log score, normal density:       1.9807608

Remarks
-------

``"kde"`` follows the shape of the draws. Its bandwidth is Silverman's rule of
thumb, :math:`0.9 \min(s, IQR/1.34)\, S^{-1/5}`, where :math:`s` is the
standard deviation of the draws (divisor *S* - 1), :math:`IQR` their
interquartile range and *S* the number of draws; if the interquartile range is
0, :math:`s` is used. An outcome far from all the draws gets a large score,
which depends strongly on the bandwidth.

``"gaussian"`` assumes the forecast is normal and uses the variance of the
draws with divisor *S* - 1.

With either method, draws that are all equal have no density and give an infinite
score, whatever the outcome.

Missing values are not accepted; drop those forecasts before the call. To test
whether two sets of forecasts differ, pass the two vectors of scores to
:func:`dmTest`.

Model
-----

.. math::

   \text{LS}_t = -\log \hat{f}_t(y_t)

where :math:`\hat{f}_t` is the density estimated from the draws of forecast
*t*.

References
----------

- Amisano, G. and R. Giacomini (2007). "Comparing density forecasts via weighted likelihood ratio tests." *Journal of Business & Economic Statistics*, 25(2), 177-190.
- Silverman, B.W. (1986). *Density Estimation for Statistics and Data Analysis*. Chapman and Hall.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`crpsEnsemble`, :func:`crpsScore`, :func:`pitTest`, :func:`dmTest`

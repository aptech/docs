tvpSvIrf
========

Purpose
-------
Impulse responses at chosen dates from a time-varying-parameter VAR with stochastic volatility, with posterior percentiles.

Format
------

.. function:: irf = tvpSvIrf(result, dates, horizon, shock_size={}, compare_to={}, quantile_levels={})

   :param result: A ``tvpSvResult`` from :func:`tvpSvFit`.
   :type result: struct

   :param dates: One or more fit dates, as stored in *result.fit_dates*, or ``"YYYY-MM-DD"`` strings for a dated fit.
   :type dates: scalar, vector or string array

   :param horizon: Last response horizon. Responses run from horizon 0 to *horizon*.
   :type horizon: scalar

   :param shock_size: Optional keyword, the size of each shock. Default = ``"date"``.

      =========== ==========================================================================
      "date"      One standard deviation at the response date.
      "average"   The contemporaneous relations at the response date, with each shock's
                  standard deviation set to that draw's geometric mean over all fit dates
                  (exp of the average of h/2). The shock has the same size at every date.
      "unit"      A unit shock: the shocked variable moves by one on impact.
      =========== ==========================================================================

   :type shock_size: string

   :param compare_to: Optional keyword, one fit date. For each kept draw the response at this date is subtracted from the response at each requested date before the percentiles are taken.
   :type compare_to: scalar or string

   :param quantile_levels: Optional keyword, increasing percentile levels strictly between 0 and 1. Default = the fit's *quantile_levels*.
   :type quantile_levels: vector

   :return irf: One row per date, horizon, response and shock, with columns *date*, *horizon*, *response* and *shock*, then one column per level named like ``q16``. With *compare_to* the level columns are named like ``diff_q16``. Response and shock numbers follow the column order of the fitted data.
   :rtype irf: dataframe

Examples
--------

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + inflation + unemployment + fed_funds");
    struct tvpSvResult fit;
    fit = tvpSvFit(data, p=2, quiet=1);

    // Responses in 1995 minus responses in 1975, draw by draw,
    // with each shock at that draw's average size
    change = tvpSvIrf(fit, "1995-01-01", 12, shock_size="average", compare_to="1975-01-01");

Remarks
-------

Each kept draw uses its coefficients and contemporaneous relations at the
requested date in a recursive identification, in the column order of the
fitted data.

With the default ``shock_size="date"``, responses at two dates differ
partly because the shocks differ in size. To compare dates, use
``shock_size="average"`` or ``"unit"``, so that the difference reflects the
transmission rather than the size of the shock.

Use *compare_to* to judge whether a response changed. Its band holds
percentiles of the per-draw difference; a band that excludes zero says the
response changed. Two separate bands that overlap do not show that it did
not.

Percentiles use the kept draws. Tail levels such as 0.05 and 0.95 need
more effective draws than 0.16 and 0.84 for the same precision.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`tvpSvFit`, :func:`tvpSvForecast`

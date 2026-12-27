bandTable
=========

Purpose
-------
Return one variable's centre and bands as a dataframe, from a forecast, from
coefficient bands or from responses.

Format
------

.. function:: tbl = bandTable(fc, "gdp_growth")
              tbl = bandTable(irf, "gdp_growth", shock="fed_funds")
              tbl = bandTable(fit, "gdp_growth")
              tbl = bandTable(irf)

   :param result: The result that holds the bands:

       - a forecast from :func:`arimaForecast`, :func:`etsForecast`,
         :func:`varForecast`, :func:`vecmForecast`, :func:`bvarForecast`,
         :func:`bvarSvForecast`, :func:`tvpSvForecast` or :func:`condForecast`
       - a result of :func:`scenarioCompare` (the difference between scenarios)
         or :func:`bvarRollingOrigin`
       - coefficient bands: a :func:`bvarFit` or :func:`arimaFit` result
       - responses: an :func:`irfCompute`, :func:`fevdCompute` or
         :func:`hdCompute` result

   :type result: struct

   :param variable: The variable, by name or number; for a BVAR fit, the
       equation. May be left out when the result has one variable. For
       :func:`bvarRollingOrigin` results give its number.
   :type variable: string or scalar

   :param shock: Optional keyword for responses, the shock by name or number;
       names match ignoring case, and an exact match comes first. With :func:`irfCompute` and :func:`fevdCompute` results, leave out both
       *variable* and *shock* to get every pair.
   :type shock: string or scalar

   :return tbl: The row label, then ``median`` (the centre of the result),
       ``mean`` where the result has one, then a lower and upper column for each
       level, for example ``lower_68``, ``upper_68``, ``lower_90``,
       ``upper_90``.

       =================================  ===========================================
       result                             row label columns
       =================================  ===========================================
       forecast, scenario comparison      date, or horizon when it has no dates
       coefficient bands                  term
       :func:`irfCompute`                 horizon, from 0
       :func:`fevdCompute`                horizon, from 1
       :func:`hdCompute`                  obs, the fitted observations from 1
       :func:`bvarRollingOrigin`          model, origin, horizon
       every response pair                horizon, shock, response
       =================================  ===========================================

   :rtype tbl: dataframe

Examples
--------

A forecast
++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));

    fit = bvarFit(data, p=4, quiet=1);
    fc = bvarForecast(fit, 8, quiet=1);

    // date, median, mean, lower_68, upper_68, lower_90, upper_90
    tbl = bandTable(fc, "gdp_growth");
    print tbl;

One response
++++++++++++

::

    irf = irfCompute(fit, 12, quiet=1);

    // GDP growth response to the funds rate shock
    tbl = bandTable(irf, "gdp_growth", shock="fed_funds");

    // 90% upper bound at horizon 4 (row 5)
    print tbl[5, "upper_90"];

    plotXY(tbl[., "horizon"], tbl[., "median" "lower_68" "upper_68"]);

Remarks
-------

Every value is the value stored in the result. Results without bands, such as
responses computed with ``interval_method="none"`` or a :func:`hdCompute`
decomposition of a :func:`varFit` result, return the centre only. A level
whose bounds the result does not have, as for some ETS forecasts, has missing
values in its columns.

``median`` is the centre of the result. For classical results it is the point
estimate or point forecast. The ``mean`` column is absent where the result
stores no mean, for example the forecasts of :func:`arimaForecast`,
:func:`varForecast`, :func:`bvarSvForecast` and :func:`tvpSvForecast`. The
``origin`` of a :func:`bvarRollingOrigin` table is the first date, or row, that
was forecast.

For an :func:`irfCompute` result computed with ``cumulative=1`` the table
holds the cumulative responses (*irf.cirf*) and their bands
(*irf.cirf_bands*), as :func:`plotIrf` and the printout show them.

In the table of every pair, the ``shock`` and ``response`` columns are numbers;
the names are in ``irf.shock_names`` and ``irf.var_names``. Under sign
identification that table leaves out the unrestricted shocks. Their columns
are an arbitrary completion of the rotation and should not be read, also when
named with *shock*.

:func:`hdCompute` tables need both *variable* and *shock*. For a BVAR fit use
``bands=1``: without bands the decomposition is taken at the posterior-mean
coefficients, which is not a median, and :func:`bandTable` refuses it. A VAR
fitted by least squares returns the centre only. For a
:func:`bvarMacroForecast` result ``wf``, pass ``wf.forecast``.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`coefTable`, :func:`plotForecast`, :func:`irfCompute`, :func:`plotIrf`

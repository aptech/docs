printForecast
=============

Purpose
-------
Print a forecast table for all or selected variables without changing the
saved forecast.

Format
------

.. function:: printForecast(fc)
              printForecast(fc, vars=vars)
              printForecast(wf)
              printForecast(wf, vars=vars)
              printForecast(wf, horizons=8)
              printForecast(wf, vars=vars, horizons=horizons)

   :param fc: A forecast from :func:`arimaForecast`, :func:`etsForecast`,
       :func:`varForecast`, :func:`vecmForecast` or :func:`bvarForecast`.
   :type fc: struct forecastResult or struct bvarForecastResult

   :param wf: Workflow result returned by :func:`bvarMacroForecast`.
   :type wf: struct bvarMacroForecastResult

   :param vars: Variables to print, in the order given. Use names from the
       forecast or 1-based column numbers. Omit or pass ``{}`` to print all
       variables. This option works with both ``fc`` and ``wf``.
   :type vars: scalar, vector, string or column of strings

   :param horizons: For ``wf`` only. A scalar ``N`` prints the first ``N`` horizons,
       up to the available forecast length. A vector selects specific 1-based
       horizons. Omit or pass ``{}`` to print all horizons. A saved forecast
       ``fc`` always prints all horizons.
   :type horizons: scalar or vector

Examples
--------

Select Variables from a Saved Forecast
++++++++++++++++++++++++++++++++++++++

Print the third and first series in that order. The table shows the 68%
band. The 90% band remains available in ``fc.bands[2]``.

::

    new;
    library timeseries;

    data = loadd(getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv"),
        "date + gdp_growth + inflation + fed_funds");
    y = selif(data, between(data[., "date"], "1960", "2020", "left"));

    fit = bvarFit(y, p=2, n_draws=2000, quiet=1);
    fc = bvarForecast(fit, 8, level=0.68|0.90, seed=42, quiet=1);
    printForecast(fc, vars={ "fed_funds", "gdp_growth" });

Select Horizons from a Macro Workflow
++++++++++++++++++++++++++++++++++++++

Using the same data, print the first four quarters for inflation, then
quarters 1, 4 and 8 for the third and first series.

::

    wf = bvarMacroForecast(
        y,
        h=8,
        holdout=20,
        lag1_prior_mean=0,
        max_lags=4,
        ic="bic",
        overall_tightness=bvarChoose(),
        baseline="ols_var",
        level=0.68,
        n_draws=2000,
        seed=42,
        quiet=1
    );

    printForecast(wf, vars="inflation", horizons=4);
    printForecast(wf, vars={ 3, 1 }, horizons={ 1, 4, 8 });

Remarks
-------

When intervals are available, the table shows the first forecast band
(``bands[1]``). Printing leaves all series and bands in the result.
Use the saved fields for calculations at full precision.

* For a :class:`forecastResult`, the point forecasts come from ``fc.forecasts``.
* For a :class:`bvarForecastResult`, the table shows predictive medians
  from ``fc.median``.
* For a :class:`bvarMacroForecastResult`, the table shows predictive medians
  from ``wf.forecast.median`` and the first band from ``wf.forecast.bands``.
  The workflow also prints the selected lag order, prior tightness, log
  marginal likelihoods when available and holdout scores when requested.

Compatibility Aliases
---------------------
:func:`bvarMacroForecastPrint` remains available as a workflow-specific
compatibility alias. New examples use :func:`printForecast`.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`bvarMacroForecast`, :func:`bvarMacroForecastPrint`, :func:`plotForecast`, :func:`bvarForecast`, :func:`bvarFit`

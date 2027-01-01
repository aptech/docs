plotForecast
============

Purpose
-------
Plot the history of a fitted series with its forecast and available intervals.

Format
------

.. function:: plotForecast(fit, fc)
              plotForecast(fit, fc, history=24)
              plotForecast(fit, fc, vars=names)
              plotForecast(fit, fc, start="1940", title="Nile forecast")
              plotForecast(wf, history=24)
              plotForecast(wf, 24)

   :param fit: The fitted model, which holds the history. One of the types in
       the table below.
   :type fit: struct

   :param fc: The forecast of that fit.
   :type fc: struct

   :param wf: Result of :func:`bvarMacroForecast`. It holds its own fit and
       forecast, so no *fc* is given.
   :type wf: struct bvarMacroForecastResult

   :param history: Optional keyword, number of final observations shown.
       Default: every observation for ARIMA, ETS and GARCH fits; for the other
       fits the last 20% of the sample or 40 observations, whichever is larger,
       capped at the sample length. A *history* above the sample length is
       refused for ARIMA, ETS and GARCH fits and shows the whole sample for the
       others. With *wf*, a scalar second argument is shorthand for *history*.
   :type history: scalar

   :param start: Optional keyword, first date shown, for a dated series:
       ``"1940"``, ``"1940-06"``, ``"1940-06-15"`` or ``"2019-Q4"`` (``"1940"``
       is read as 1940-01-01). Observations dated on or after it are shown.
       Give *history* or *start*, not both.
   :type start: string

   :param dates: Optional keyword, time values for the observations, for example
       years, used in place of the dates of the fit. Forecast times continue
       with the last spacing.
   :type dates: Nx1 vector

   :param title: Optional keyword, title of a figure with one variable. Default:
       the model or variable name, followed by the band levels.
   :type title: string

   :param vars: Optional keyword, the variables to draw, one panel each, in the
       order given: a string array of variable names or a vector of column
       numbers. A name or number may appear once. Default: every variable.
   :type vars: string array or vector

   :param output_dir: Optional keyword, folder in which the figure is saved as
       ``forecast.png``. It is created if it does not exist, and an earlier
       ``forecast.png`` there is replaced. Default: draw only.
   :type output_dir: string

Accepted pairs
--------------

======================  ==============================  ====================================
*fit*                   *fc*                            drawn
======================  ==============================  ====================================
:class:`arimaResult`    :func:`arimaForecast`           series, forecast, prediction bands
:class:`etsResult`      :func:`etsForecast`             series, forecast, prediction bands
:class:`varResult`      :func:`varForecast`             each variable, forecast, bands
:class:`vecmResult`     :func:`vecmForecast`            each variable, forecast, bands
:class:`bvarResult`     :func:`bvarForecast`            each variable, median, credible bands
:class:`bvarSvResult`   :func:`bvarSvForecast`          each variable, median, credible bands
:class:`varResult`      :func:`condForecast`            each variable, median, bands, assumed values
:class:`bvarResult`     :func:`condForecast`            each variable, median, bands, assumed values
:class:`garchResult`    :func:`garchForecast`           conditional volatility, then its forecast
======================  ==============================  ====================================

:func:`tvpSvFit` results are not accepted.

Examples
--------

ARIMA forecast
++++++++++++++

::

    new;
    library timeseries;

    nile = loadd(getGAUSSHome("pkgs/timeseries/examples/data/nile.csv"));
    fit = autoArima(nile);
    fc = arimaForecast(fit, 10);

    // Whole series
    plotForecast(fit, fc);

    // From 1940 on
    plotForecast(fit, fc, start="1940");

    // The last 30 observations
    plotForecast(fit, fc, history=30);

BVAR forecast
+++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    // Use 1960Q1-2019Q4 from the shipped vintage.
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));

    fit = bvarFit(data, p=4, quiet=1);
    fc = bvarForecast(fit, 8, quiet=1);

    plotForecast(fit, fc);

    // One variable, with the last 24 quarters of history
    plotForecast(fit, fc, vars=2, history=24);

GARCH volatility
++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + inflation");
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));

    fit = garchFit(data, p=1, q=1, quiet=1);
    fc = garchForecast(fit, 10, quiet=1);

    plotForecast(fit, fc, history=80);

Workflow result
+++++++++++++++

With ``wf`` returned by :func:`bvarMacroForecast`:

::

    plotForecast(wf, history=24);

Save to a file
++++++++++++++

With a fit and its forecast:

::

    plotForecast(fit, fc, output_dir="figures");

Remarks
-------

**Layout:** Each variable has its own panel. The default title includes the
interval levels when available. The history is a black line, or a black dot
when only one observation is shown.

For a one-step forecast, a blue diamond marks the forecast at its date.
Vertical bars show the available intervals. For longer forecasts, the blue
line shows the forecasts and shading shows the intervals. When several
intervals are shown, the widest is the lightest.

**Dates:** The time axis uses the dates stored in the fit when the data had a
date column, otherwise 1, 2, ..., N. Pass
the forecast of the same fit: a forecast with other variables, or another order
of them, is refused, and when the fit and the forecast both carry dates
and *dates* is not given, forecast dates that are not the next periods after
the fitted dates are refused. A history with missing periods is drawn on a
decimal-year axis.

After :func:`bvarSvFit` on unevenly spaced dates the forecast has no dates and
the axis is 1, 2, ..., N.

**Assumed values:** After :func:`condForecast`, a circle marks each value fixed
by *path*. For a one-step forecast the circle replaces the diamond at that
value. A title with "average assumed" marks a
variable with a condition on its average.

**Bands:** The bands are those of the forecast, at its levels. Some ETS models
have no analytic prediction interval; their plot shows the point forecast only.
A GARCH figure has no bands.

Each call opens its own graph window.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`printForecast`, :func:`bandTable`, :func:`plotResiduals`, :func:`condForecast`, :func:`bvarMacroForecast`

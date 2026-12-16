bvarSvForecast
==============

Purpose
-------
Simulate density forecasts from a BVAR with stochastic volatility.

Format
------

.. function:: dfc = bvarSvForecast(result, h, n_paths={}, seed={}, level={}, parameter_drift={}, quiet=0, xreg_future={}, ctl={})

   :param result: A :class:`bvarSvResult` structure from :func:`bvarSvFit`. A fit saved and loaded in a later session gives the same forecast.
   :type result: struct

   :param h: forecast horizon, the number of steps ahead.
   :type h: scalar

   :param n_paths: Optional keyword, simulated futures per kept draw. Default = 1, which gives 2,000 futures from a default fit. Overrides the control.
   :type n_paths: scalar

   :param seed: Optional keyword, random seed of the simulation, an integer from 0 to 9007199254740991. Default = 42; overrides the control.
   :type seed: scalar

   :param level: Optional keyword, central masses of the credible bands, each strictly between 0 and 1, in ascending order. Default = ``{ 0.68, 0.90 }``; overrides the control.
   :type level: scalar or vector

   :param parameter_drift: Optional keyword. Only 1, the default, is accepted: the coefficients of a :func:`bvarSvFit` model are constant, and the log variances always step forward. The setting 0 belongs to :func:`tvpSvForecast`.
   :type parameter_drift: scalar

   :param quiet: Optional keyword, set to 1 to suppress the printed table. Default = 0.
   :type quiet: scalar

   :param xreg_future: Optional keyword, future values of the exogenous regressors, one row per step and one column per regressor, in the order of the fit. When both this and the fit's *xreg* are dataframes, the column names must match too. Required when the fit has *xreg*; refused otherwise.
   :type xreg_future: h x n_exo matrix or dataframe

   :param ctl: Optional keyword, an instance of an :class:`svForecastControl` structure. An instance is initialized by calling :func:`svForecastControlCreate` and the following members can be set:

       .. include:: include/svforecastcontrol.rst

   :type ctl: struct

   *ctl* must be a ``svForecastControl`` structure or ``{}`` (omitted).
   Other values or structure types are refused.

   :return dfc: An instance of a :class:`densityForecastResult` structure containing:

       .. include:: include/densityforecastresult.rst

   :rtype dfc: struct

Examples
--------

Forecast two years ahead
++++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    // Use 1960Q1-2019Q4 from the shipped vintage.
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));

    // Growth is centered at 0; persistent inflation and the funds rate at 1.
    fit = bvarSvFit(data, p=2, lag1_prior_mean={ 0, 1, 1 }, quiet=1);

    fc = bvarSvForecast(fit, 8);

    plotForecast(fit, fc, dates=asDate(fit.dates));

The printout:

::

    ================================================================================
    BVAR-SV Density Forecast: 8 steps
    Futures: 2000 (2000 kept draws x 1)
    Point forecast: median of the futures
    ================================================================================
    Unstable draw fraction (kept draws with an explosive VAR): 0.1335

    gdp_growth
    Period        Median    68% lo    68% hi    90% lo    90% hi
    ------------------------------------------------------------
    2020Q1         3.206     1.535     4.833     0.340     6.027
    2020Q2         2.963     1.327     4.635     0.053     5.831
    2020Q3         2.930     1.189     4.728    -0.339     6.271
    2020Q4         2.971     1.102     4.804    -0.543     6.385
    2021Q1         2.925     1.001     4.902    -0.685     6.329
    2021Q2         2.999     0.949     4.987    -0.712     6.375
    2021Q3         2.991     0.968     5.008    -0.838     6.642
    2021Q4         3.024     0.960     5.029    -0.565     6.859

    inflation
    Period        Median    68% lo    68% hi    90% lo    90% hi
    ------------------------------------------------------------
    2020Q1         2.274     0.999     3.504    -0.107     4.625
    2020Q2         2.294     0.760     3.747    -0.662     5.018
    2020Q3         2.142     0.392     3.764    -1.182     5.168
    2020Q4         2.183     0.139     3.948    -1.638     5.382
    2021Q1         2.059     0.064     3.959    -1.876     5.433
    2021Q2         2.075    -0.079     4.085    -2.029     5.845
    2021Q3         2.053    -0.139     4.260    -2.127     6.045
    2021Q4         2.047    -0.077     4.220    -2.300     6.137

    fed_funds
    Period        Median    68% lo    68% hi    90% lo    90% hi
    ------------------------------------------------------------
    2020Q1         1.491     1.086     1.857     0.661     2.232
    2020Q2         1.448     0.728     2.107    -0.008     2.828
    2020Q3         1.469     0.511     2.383    -0.556     3.282
    2020Q4         1.488     0.360     2.591    -0.964     3.807
    2021Q1         1.512     0.181     2.839    -1.454     4.442
    2021Q2         1.550     0.059     3.019    -1.650     4.984
    2021Q3         1.591    -0.033     3.337    -2.252     5.405
    2021Q4         1.617    -0.188     3.545    -2.455     5.798
    ================================================================================

Choose the bands
++++++++++++++++

Continuing the example above, ask for a 50% and an 80% band of the inflation
forecast:

::

    fc = bvarSvForecast(fit, 4, level={ 0.5, 0.8 }, quiet=1);

    tbl = bandTable(fc, "inflation");
    print tbl;

Output:

::

                date           median         lower_50         upper_50         lower_80         upper_80
              2020Q1        2.2738067        1.4701032        3.0878355       0.61226954        3.9614843
              2020Q2        2.2935226        1.2488320        3.2300320       0.20919116        4.3200591
              2020Q3        2.1420061       0.98658985        3.2433847      -0.25435699        4.3736579
              2020Q4        2.1828208       0.84951312        3.2902207      -0.49739538        4.6039696

Probability of an event
+++++++++++++++++++++++

*fc.draws* holds every simulated future, so the probability of any event is
the share of the futures in which it happens. Continuing the example above,
this is the probability that GDP growth is negative in at least one of the
next four quarters:

::

    fc = bvarSvForecast(fit, 4, n_paths=10, quiet=1);

    // Each future takes fc.h rows. Put them in rows, one column per quarter.
    growth = reshape(fc.draws[., 1], fc.n_draws, fc.h);
    print "Futures:" fc.n_draws;
    print "Probability of a negative quarter:" meanc(minc(growth') .< 0);

Output:

::

    Futures:       20000.000
    Probability of a negative quarter:      0.17560000

Forecast with exogenous regressors
++++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds + unemployment");
    // Use 1960Q1-2019Q4 from the shipped vintage.
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));

    y = data[., "date" "gdp_growth" "inflation" "fed_funds"];
    x = data[., "unemployment"];
    fit = bvarSvFit(y, p=2, xreg=x, lag1_prior_mean={ 0, 1, 1 }, quiet=1);

    // Assume that unemployment rises from 3.6% to 4.2% over the year.
    x_future = { 3.6, 3.8, 4.0, 4.2 };
    fc = bvarSvForecast(fit, 4, xreg_future=x_future, quiet=1);
    print fc.median;

Output:

::

           3.0999436        2.3410492        1.5798299
           2.8551516        2.3540592        1.6467524
           2.8058989        2.3270905        1.7798460
           2.8499500        2.3474378        1.9008692

Remarks
-------

**How a future is simulated.** For each kept draw of the coefficients,
loadings and volatility parameters, the forecast simulates *n_paths* futures.
At each step s, the log variance of each shock moves forward from its value at
the last sample date, and the shocks are drawn with those variances:

.. math::

   h_{i,T+s} &= \mu_i + \phi_i (h_{i,T+s-1} - \mu_i) + \sigma_i \eta_{i,T+s} \\
   L e_{T+s} &= \varepsilon_{T+s}, \qquad \varepsilon_{i,T+s} \sim N(0, \exp(h_{i,T+s}))

The VAR then gives :math:`y_{T+s}` from its lags, the constant, the future
regressors and :math:`e_{T+s}`. The bands therefore include the uncertainty
about the parameters, the future volatilities and the future shocks. The shocks
follow the order of the columns in the fit, first variable first; see
:func:`bvarSvFit`. In the simulation each log variance is held between -50 and
50.

**Point forecast.** The median of the futures is the point forecast.
*dfc.mean* is empty.

**Futures that are left out.** A kept draw can imply an explosive VAR, and a
simulated future can then grow until it is infinite. Such a future is left out
at every horizon, so that all outputs use the same futures. *dfc.n_dropped_draws*
counts them, and a warning is printed even with ``quiet=1``. If no future is
finite, the forecast stops with a message. Explosive draws whose futures stay
finite are used; *dfc.unstable_draw_fraction* repeats their share of the fit's
kept draws.

**Dates.** *dfc.forecast_dates* continues the dates of the fit. It is empty when
the fit has no dates, fewer than three dates, or dates
that are not evenly spaced by day, week, month, quarter or year. The
rows of the printed table are then numbered by horizon.

**Memory.** The futures are always returned in *dfc.draws*, which holds
n_kept x *n_paths* x h x m numbers of 8 bytes. A request that would need more than
4 GB during the simulation is refused; use fewer paths, a shorter horizon or a
fit with fewer kept draws.

**Conditional forecasts.** :func:`condForecast` does not take :func:`bvarSvFit`
results.

References
----------

- Clark, T.E. (2011). "Real-time density forecasts from Bayesian vector autoregressions with stochastic volatility." *Journal of Business & Economic Statistics*, 29(3), 327-341.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`bvarSvFit`, :func:`svForecastControlCreate`, :func:`plotForecast`, :func:`bandTable`, :func:`fcScore`, :func:`tvpSvForecast`

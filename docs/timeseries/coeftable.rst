coefTable
=========

Purpose
-------
Return the coefficient table of a fitted model as a dataframe.

Format
------

.. function:: tbl = coefTable(fit)
              tbl = coefTable(fit, equation="gdp_growth")

   :param fit: A result of :func:`varFit`, :func:`bvarFit`, :func:`arimaFit`,
       :func:`autoArima`, :func:`etsFit` or :func:`autoEts`.
   :type fit: struct

   :param equation: Optional keyword for VAR and BVAR fits, one equation, by
       variable name or number. Default: every equation, stacked. ARIMA and ETS
       fits have one equation and refuse it.
   :type equation: string or scalar

   :return tbl: One row per coefficient. VAR and BVAR tables start with the text
       columns ``equation`` and ``term``, ARIMA and ETS tables with ``term``.
       The numbers follow:

       =========================  ==================================================
       *fit*                      columns
       =========================  ==================================================
       :class:`varResult`         coef, se, t_stat, p_value
       :class:`bvarResult`        median, sd, then a lower and upper column per level
                                  (lower_68, upper_68, lower_90, upper_90)
       :class:`arimaResult`       coef, se, t_stat, p_value, then a lower and upper
                                  column per level (lower_95, upper_95)
       :class:`etsResult`         coef. Rows: the smoothing parameters the model
                                  has (alpha, beta, gamma, phi), then the initial
                                  states (init_level, init_trend, init_season_1
                                  to init_season_p)
       =========================  ==================================================

   :rtype tbl: dataframe

Examples
--------

BVAR coefficients with bands
++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));

    fit = bvarFit(data, p=4, level=0.68|0.90, quiet=1);

    tbl = coefTable(fit, equation="gdp_growth");
    print tbl;

One VAR equation
++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));

    fit = varFit(data, p=4, quiet=1);

    print coefTable(fit, equation="gdp_growth");

ARIMA coefficients
++++++++++++++++++

::

    new;
    library timeseries;

    y = loadd(getGAUSSHome("pkgs/timeseries/examples/data/airpassengers.csv"), "value");

    // Airline model for the logged series: rows MA(1) and SMA(1)
    fit = arimaFit(ln(y), d=1, q=1, sd=1, sq=1, period=12, quiet=1);

    tbl = coefTable(fit);
    print tbl;

    // p-values as a column
    pvals = tbl[., "p_value"];

Remarks
-------

The values are the fields of the fit: ``b``, ``se``, ``t_stat`` and ``p_value`` for
a VAR; ``b_median``, ``b_sd`` and ``b_bands`` for a BVAR; ``coefs``, ``se``,
``t_stat``, ``p_value`` and ``coef_bands`` for ARIMA; ``alpha``, ``beta``,
``gamma``, ``phi``, ``init_level``, ``init_trend`` and ``init_season`` for ETS
(``sigma2`` and ``aicc`` stay in the fit and its printed summary). A VAR
returned by :func:`vecmToVar` is refused; use :func:`vecmResults`.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`bandTable`, :func:`varResults`, :func:`arimaResults`, :func:`etsResults`

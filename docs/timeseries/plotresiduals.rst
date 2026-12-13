plotResiduals
=============

Purpose
-------
Plot residual checks for a fitted model: the residual series, its
autocorrelations and a histogram. One figure per variable.

Format
------

.. function:: plotResiduals(fit)
              plotResiduals(fit, vars=names)
              plotResiduals(fit, dates=years)

   :param fit: A result of :func:`arimaFit`, :func:`autoArima`, :func:`etsFit`,
       :func:`autoEts`, :func:`varFit`, :func:`vecmFit`, :func:`bvarFit` or
       :func:`garchFit`.
   :type fit: struct

   :param dates: Optional keyword, time values for the observations of the
       fitted series, used in place of the dates of the fit.
   :type dates: Nx1 vector

   :param vars: Optional keyword, the variables to draw: a string array of names
       or a vector of column numbers. Default: every variable.
   :type vars: string array or vector

Examples
--------

ARIMA residuals
+++++++++++++++

::

    new;
    library timeseries;

    nile = loadd(getGAUSSHome("pkgs/timeseries/examples/data/nile.csv"));
    fit = autoArima(nile, quiet=1);

    plotResiduals(fit);

One equation of a VAR
+++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));

    fit = varFit(data, p=4, quiet=1);

    plotResiduals(fit, vars="inflation");

Remarks
-------

**Panels:** The residual series with a zero line across the top; below it the
autocorrelations with lines at :math:`\pm 1.96 / \sqrt{T}`, and a histogram.
The number of lags is :math:`\lfloor 10 \log_{10} T \rfloor`, capped at
:math:`T-1`, where *T* is the number of residuals used.

**Ljung-Box:** ARIMA, ETS and GARCH figures report a Ljung-Box test in the title
of the autocorrelation panel. For ARIMA and ETS fits it is the test
:func:`arimaDiagnostics` and :func:`etsDiagnostics` return.

**GARCH:** The figure shows the standardized residuals.

**Start-up rows** without a residual are not drawn. VAR, VECM and BVAR
residuals start after the first *p* observations.

Each figure opens its own graph window.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`arimaDiagnostics`, :func:`varDiagnostics`, :func:`garchDiagnostics`, :func:`plotForecast`

etsForecast
===========

Purpose
-------
Generate forecasts from a fitted ETS model.

Format
------

.. function:: fc = etsForecast(result, h)
              fc = etsForecast(result, h, level=0.90)
              fc = etsForecast(result, h, level=0.80|0.95)

   :param result: an instance of an :class:`etsResult` structure returned by :func:`etsFit` or :func:`autoEts`.
   :type result: struct

   :param h: forecast horizon.
   :type h: scalar

   :param level: Optional keyword, central mass of the prediction band: one value, or an ascending vector for several bands, each strictly between 0 and 1. Default = 0.95. Each level gives one element of *fc.bands*. A level below 0.5 prints one line saying that *level* is a central mass: 0.16 gives a 16% band, not an 84% one.

       Bayesian results show 68% and 90% bands; classical forecasts show 95%; use ``level=`` for any other.

   :type level: scalar or vector

   :param quiet: Optional keyword, 1 to leave out the line printed when a level is below 0.5. Default = 0.
   :type quiet: scalar

   :return fc: An instance of a :class:`forecastResult` structure containing:

       .. include:: include/forecastresult.rst

   :rtype fc: struct

Examples
--------

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/nile.csv");
    y = loadd(fname);

    result = autoEts(y);
    fc = etsForecast(result, 10, level=0.90);

    print fc.forecasts;

Remarks
-------

The wrapper stores the original series inside ``result.y`` when the ETS model is
fit, so you can call :func:`etsForecast` directly on the returned result
structure without re-supplying the data. Forecasts use the fitted model
components and smoothing parameters stored in ``result``.

The prediction intervals use the innovation variance SSE / (*n* -
``result.n_params``), which allows for the estimated parameters. For the
result :func:`autoEts` returns on a constant series, which estimates nothing,
that is ``result.sigma2``. An exact fit, with all residuals 0, gives an interval of
zero width.

Models with additive errors and a multiplicative season, ETS(A,N,M),
ETS(A,A,M) and ETS(A,Ad,M), have no analytic prediction interval: their
``fc.se`` and the *lower* and *upper* of every band in ``fc.bands`` are missing.

:func:`etsForecast` refuses an *h* that is not a whole number of at least 1, a
*level* not strictly between 0 and 1, a result whose *status* is nonzero, a
result that no fit filled, and a result edited so that it no longer describes a
fitted model: a missing parameter or initial state, the wrong number of initial
states, or a value such as ``alpha`` = 1.5.

Library
-------
timeseries

Source
------
arima.src

.. seealso:: Functions :func:`etsFit`, :func:`autoEts`

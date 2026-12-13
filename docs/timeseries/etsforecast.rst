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

   :param level: Optional keyword, central mass of the prediction band: one value, or an ascending vector for several bands, each strictly between 0 and 1. Default = 0.95. Each level gives one element of *fc.bands*.

       Bayesian results show 68% and 90% bands; classical forecasts show 95%; use ``level=`` for any other.

   :type level: scalar or vector

   :param quiet: Optional keyword, reserved output-control argument. Default = 0.
   :type quiet: scalar

   :param on_error: Optional keyword, ``"stop"`` ends the program when the
                    forecast is refused; ``"return"`` returns *fc* with
                    *fc.status* and *fc.status_message* set and prints no
                    warning or refusal message. Default = ``"stop"``.
   :type on_error: string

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

The prediction intervals use the innovation variance SSE / (``result.n_obs`` -
``result.n_params``), which allows for the estimated parameters. For the
result :func:`autoEts` returns on a constant series, which estimates nothing,
that is ``result.sigma2``. An exact fit, with all residuals 0, gives an interval of
zero width.

Models with additive errors and a multiplicative season, ETS(A,N,M),
ETS(A,A,M) and ETS(A,Ad,M), have no analytic prediction interval: their
``fc.se`` and the *lower* and *upper* of every band in ``fc.bands`` are missing.
They are also missing when the series has no more observations than
``result.n_params``.

In both cases the point forecasts are returned with a warning that names the
cause, for example ``etsForecast: Warning: ETS(ANM) has no analytic prediction
interval, so fc.se and the limits in fc.bands are missing.`` It is kept in
``fc.warning_message`` and printed, even with ``quiet=1``, unless
``on_error="return"``. ``fc.status`` does not change.

:func:`etsForecast` refuses an *h* that is not a whole number of at least 1, a
*level* not strictly between 0 and 1, a result whose *status* is neither 0 nor
2, a result that no fit filled, and a result edited so that it no longer
describes a fitted model: a missing parameter or initial state, the wrong
number of initial states, or a value such as ``alpha`` = 1.5. A missing or
non-finite value in the result (a parameter, an initial state or *y*) has
status 6; a parameter outside its range, or another edit that leaves values
no fitted model can have, has status 4; the other refusals have status 7.
By default a refusal ends the program; with ``on_error="return"`` it returns
*fc* with *fc.status* and *fc.status_message* set.

A fit with status 2, one whose optimizer did not converge, is forecast from
its last estimates: *fc.status* is 2 and the warning ``etsForecast: Warning:
the fit did not converge, so these forecasts use its last estimates.`` is
printed, except under ``on_error="return"``, and kept in
*fc.status_message*.

Library
-------
timeseries

Source
------
arima.src

.. seealso:: Functions :func:`etsFit`, :func:`autoEts`

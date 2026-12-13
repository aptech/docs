autoEts
========

Purpose
-------
Automatically select and fit an ETS model by information criterion.

Format
------

.. function:: result = autoEts(y)
              result = autoEts(y, ctl)
              result = autoEts(y, period=12)

   :param y: one time series with no missing values.
   :type y: Nx1 vector, or a dataframe with a date column and one series

   :param ctl: Optional input, an instance of an :class:`etsControl` structure. Anything else, such as a number, stops the program with a message; give the seasonal period as ``period=``. An instance is initialized by calling :func:`etsControlCreate` and the following members can be set:

       .. include:: include/etscontrol.rst

   :type ctl: struct

   :param period: Optional keyword, seasonal period. Overrides ``ctl.period`` when supplied.
   :type period: scalar

   :param quiet: Optional keyword, set to 1 to suppress printed output. Overrides ``ctl.quiet``.
   :type quiet: scalar

   :return result: An instance of an :class:`etsResult` structure containing:

       .. include:: include/etsresult.rst

   :rtype result: struct

Examples
--------

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/usaccdeaths.csv");
    y = loadd(fname);

    ctl = etsControlCreate();
    ctl.period = 12;

    result = autoEts(y, ctl);
    print "Selected model:" result.model;

Remarks
-------

Use :func:`autoEts` when you want the wrapper to choose the supported ETS
specification automatically. The selected model label is stored in
``result.model`` and the full fitted state is stored in the returned
:class:`etsResult`. For seasonal data, set ``ctl.period`` or pass the
``period`` keyword so seasonal candidates use the intended frequency.

The search of :func:`autoEts` does not use the values of ``ctl.trend`` or
``ctl.season``, though a value other than -1, 0, 1 or 2 is refused. It searches
no, additive and damped trends with no, additive and multiplicative seasons,
except an additive error with a multiplicative season. It searches seasonal
forms only when *period* is 2 to 24 and *y* has at least two full seasons.
``ctl.error`` limits the search to one error type.

The search also leaves out models that cannot be fitted to *y*: models with a
multiplicative error or season when *y* has a zero or negative value, and
models with at least *n_obs* - 1 parameters, where *n_obs* is the number of rows of *y*. The minimum length that
:func:`etsFit` requires of a fixed model does not apply here.

**Very short series.** With 2 to 4 observations no model has a finite AICc, so
there is nothing to compare. Unless the values are all equal, :func:`autoEts`
then returns simple exponential smoothing, ``"ANN"``, fitted to those
observations, with ``result.aicc`` = +INF. With 2 observations
``result.sigma2_bc`` is also missing, and :func:`etsForecast` gives no
interval. With ``ctl.error = 1`` a series this short is refused.

Such a result comes with a warning, for example ``autoEts: Warning: y has 3
observations, too few to compare models (AICc needs at least 5). Returned
simple exponential smoothing, ETS(ANN), without a comparison.`` It is kept in
``result.warning_message`` and printed, even with ``quiet=1``, unless
``ctl.on_error = "return"``. The warning does not change ``result.status``.
With ``ctl.error = 0`` a single observation, or 2 to 4 equal ones, gives
the same result and warning.

**Second search.** After it has fitted every candidate, :func:`autoEts` takes
the two models with the lowest AICc that it may choose and fits them again,
from the same starting values and with a tolerance of 1e-12 (or ``ctl.tol`` if
that is smaller). It keeps the better fit of each. A looser ``ctl.tol`` does not apply to this second search.
``ctl.max_iters`` limits each Nelder-Mead run in both. A candidate that did
not converge can still be chosen if it has the lowest AICc. Then
:func:`autoEts` returns it with ``result.converged`` = 0 and
``result.status`` = 2, and prints one warning that names the chosen model,
for example ``autoEts: Warning: the optimizer did not converge for ETS(MNN)
within ctl.max_iters; the estimates may be unreliable.`` The warning is kept
in ``result.status_message`` and, with ``ctl.on_error = "return"``, is not
printed. Candidates that are not chosen print nothing. :func:`etsFit` searches
a named model once, so it can end with a higher AICc than :func:`autoEts` did
for the same model.

**Differences between platforms.** On a few long monthly series a search stops
at ``ctl.max_iters`` before it converges, and the estimates and information
criteria then differ between Mac and Linux.

**Constant series.** When *y* is constant to about 8 significant digits (the
values that differ from the first value differ from it, on average, by at most
1.5e-8 of their mean absolute value) and ``ctl.error`` is -1, the default,
:func:`autoEts` does not search. It returns simple exponential smoothing, ``"ANN"``, with ``result.alpha`` =
0.99999 and the first value of *y* as the initial level. Nothing is estimated:
``result.n_params`` is 0, ``result.sigma2`` is the mean squared residual (0 for
a series whose values are all equal), and the log-likelihood and information
criteria are missing values. :func:`etsForecast` forecasts the last level, with
an interval of zero width for a series whose values are all equal.

When the differing values average 1.5e-8 or less in absolute value, their
differences from the first value are compared with 1.5e-8 itself. Rescale a
series recorded in very small units. With ``ctl.error`` 0 or 1,
:func:`autoEts` searches a constant series as it does any other.

Library
-------
timeseries

Source
------
arima.src

.. seealso:: Functions :func:`etsFit`, :func:`etsForecast`, :func:`etsControlCreate`

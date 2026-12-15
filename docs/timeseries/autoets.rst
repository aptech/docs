autoEts
========

Purpose
-------
Automatically select and fit an ETS model by information criterion.

Format
------

.. function:: result = autoEts(y)
              result = autoEts(y, 12)
              result = autoEts(y, 12, model="MZZ")
              result = autoEts(y, ctl=ctl)

   :param y: one time series with no missing values.
   :type y: Nx1 vector, or a dataframe with a date column and one series

   :param period: Optional input, the seasonal period, such as 12 for monthly data or 4 for quarterly data. Default = 1, no season. A model with a season needs a period from 2 to 24.
   :type period: scalar

   :param model: Optional keyword, the error, the trend and the season of the model, in that order. Default = ``"ZZZ"``.

       ======== =================================================================
       Error    ``A`` additive, ``M`` multiplicative.
       Trend    ``N`` none, ``A`` additive, ``Ad`` damped additive.
       Season   ``N`` none, ``A`` additive, ``M`` multiplicative.
       ======== =================================================================

       A ``Z`` in any place lets the search choose that part. The parts that
       are given are kept: ``"AAdN"`` fits exactly that model, and ``"ZZN"``
       chooses among the models with no season. Upper and lower case are the
       same.

   :type model: string

   :param ctl: Optional keyword, an instance of an :class:`etsControl` structure, for settings used in many calls. A keyword given in the same call overrides the member of the same name, and *ctl* itself is not changed. An instance is initialized by calling :func:`etsControlCreate` and the following members can be set:

       .. include:: include/etscontrol.rst

   :type ctl: struct

   :param quiet: Optional keyword, set to 1 to suppress printed output. Default = 0.
   :type quiet: scalar

   :param max_iters: Optional keyword, maximum iterations of each optimizer run. Default = 2000.
   :type max_iters: scalar

   :param tol: Optional keyword, relative convergence tolerance. Default = 1e-8.
   :type tol: scalar

   :param on_error: Optional keyword, ``"stop"`` ends the program when the fit is refused; ``"return"`` returns the result with *result.status* and *result.status_message* set and prints no message. Default = ``"stop"``.
   :type on_error: string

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

    // Monthly data: period 12.
    result = autoEts(y, 12);
    print "Selected model:" result.model;

    // Search only the models with a multiplicative season.
    result = autoEts(y, 12, model="ZZM");

Remarks
-------

:func:`autoEts` and :func:`etsFit` are the same procedure: both choose the
parts of the model that are ``Z`` in *model*, and with all three parts given
both fit that model. The label of the chosen model is stored in
``result.model``. For seasonal data give the *period*, so that the search
considers models with a season.

The search covers both error types and no, additive and damped trends, with
no, additive and multiplicative seasons. It leaves out an additive error with a
multiplicative season, because the forecast variance of these models can be
infinite: ``model="AZM"`` is refused, and ``model="ANM"`` fits that model. The
parts given in *model* limit the search. With the season left to the search,
it considers models with a season only when *period* is 2 to 24 and *y* has at
least two full seasons. With a season given, it refuses a *period* outside 2
to 24 and a *y* with less than two full seasons.

The search also leaves out models that cannot be fitted to *y*: models with a
multiplicative error or season when *y* has a zero or negative value, and
models with at least *n_obs* - 1 parameters, where *n_obs* is the number of rows of *y*. The minimum length that
a named model requires (see :func:`etsFit`) does not apply to a search.
A multiplicative error or season that is given in *model* is refused when *y*
has a zero or negative value.

**Very short series.** With 2 to 4 observations no model has a finite AICc, so
there is nothing to compare. Unless the values are all equal, :func:`autoEts`
then returns simple exponential smoothing, ``"ANN"``, fitted to those
observations, with ``result.aicc`` = +INF. With 2 observations
``result.sigma2_bc`` is also missing, and :func:`etsForecast` gives no
interval. When *model* rules out ``"ANN"``, a series too short to compare the
models left is refused, for example ``autoEts: model="MZZ" needs at least 5
observations; y has 4.``

Such a result comes with a warning, for example ``autoEts: Warning: y has 3
observations, too few to compare models (AICc needs at least 5). Returned
simple exponential smoothing, ETS(ANN), without a comparison.`` It is kept in
``result.warning_message`` and printed, even with ``quiet=1``, unless
``on_error="return"``. The warning does not change ``result.status``.
With ``model="AZZ"`` a single observation, or 2 to 4 equal ones, gives
the same result and warning.

**Second search.** After it has fitted every candidate, :func:`autoEts` takes
the two models with the lowest AICc that it may choose and fits them again,
from the same starting values and with a tolerance of 1e-12 (or *tol* if
that is smaller). It keeps the better fit of each. A looser *tol* does not apply to this second search.
*max_iters* limits each Nelder-Mead run in both. A candidate that did
not converge can still be chosen if it has the lowest AICc. Then
:func:`autoEts` returns it with ``result.converged`` = 0 and
``result.status`` = 2, and prints one warning that names the chosen model,
for example ``autoEts: Warning: the optimizer did not converge for ETS(MNN)
within max_iters; the estimates may be unreliable.`` The warning is kept
in ``result.status_message`` and, with ``on_error="return"``, is not
printed. Candidates that are not chosen print nothing. A model with all three parts
given is searched once, so it can end with a higher AICc than the search gave
for the same model.

**Differences between platforms.** On a few long monthly series a search stops
at *max_iters* before it converges, and the estimates and information
criteria then differ between Mac and Linux.

**Errors that always stop.** These end the program even with ``on_error="return"``: an *on_error* other
than ``"stop"`` or ``"return"``, a *ctl* that is not an :class:`etsControl`
structure, and a structure given as the second argument, which is the period.

**Constant series.** When *y* is constant to about 8 significant digits (the
values that differ from the first value differ from it, on average, by at most
1.5e-8 of their mean absolute value) and *model* is ``"ZZZ"``, the default,
:func:`autoEts` does not search. It returns simple exponential smoothing, ``"ANN"``, with ``result.alpha`` =
0.99999 and the first value of *y* as the initial level. Nothing is estimated:
``result.n_params`` is 0, ``result.sigma2`` is the mean squared residual (0 for
a series whose values are all equal), and the log-likelihood and information
criteria are missing values. :func:`etsForecast` forecasts the last level, with
an interval of zero width for a series whose values are all equal.

When the differing values average 1.5e-8 or less in absolute value, their
differences from the first value are compared with 1.5e-8 itself. Rescale a
series recorded in very small units. With a part of the model given,
:func:`autoEts` searches a constant series as it does any other.

Library
-------
timeseries

Source
------
arima.src

.. seealso:: Functions :func:`etsFit`, :func:`etsForecast`, :func:`etsControlCreate`

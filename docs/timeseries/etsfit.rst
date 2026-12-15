etsFit
======

Purpose
-------
Fit an ETS (exponential smoothing) model to a univariate time series. The parts of the model that are not given are chosen by AICc.

Format
------

.. function:: result = etsFit(y)
              result = etsFit(y, 12)
              result = etsFit(y, 12, model="ZZM")
              result = etsFit(y, model="AAdN")
              result = etsFit(y, ctl=ctl)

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

Let the search choose
+++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/usaccdeaths.csv");
    y = loadd(fname);

    // Monthly data: period 12. The model is chosen by AICc.
    result = etsFit(y, 12);

    // Choose only among the models with no season.
    result = etsFit(y, 12, model="ZZN");

Fit a named model
+++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/nile.csv");
    y = loadd(fname);

    // Additive error, additive trend, no season.
    result = etsFit(y, model="AAN");

Fit a named seasonal model
++++++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/usaccdeaths.csv");
    y = loadd(fname);

    // Additive error, damped additive trend, additive season.
    result = etsFit(y, 12, model="AAdA");

Remarks
-------

With a ``Z`` in *model*, as in the default ``"ZZZ"``, :func:`etsFit` searches
the models that keep the parts given and returns the one with the lowest AICc.
The search is described in :func:`autoEts`, which is the same procedure. With
all three parts given, :func:`etsFit` fits that model and nothing else.

Use ``etsResults`` to reprint the formatted summary, :func:`etsForecast` to
generate forecasts, and ``etsDiagnostics`` to run residual checks.

**Data that are not positive.** A model with a multiplicative error or a
multiplicative season needs strictly positive data. :func:`etsFit` refuses
such a model when *y* has a zero or negative value, for example
``etsFit: ETS(MNN): a multiplicative error or season requires strictly
positive data; y has a zero or negative value.`` Fit a model with an additive
error and season instead.

**Short series.** A model needs more observations than its number of
parameters plus 4. The parameters are the smoothing parameters and the initial
states: 2 for the level, 2 more for a trend, 1 more for damping and *period*
more for a season. A shorter series is refused with a message that names the
minimum, for example ``etsFit: ETS(ANA) needs at least 19 observations for
period 12 (14 parameters + 5); y has 18.``

These two checks apply to a named model. For a search see :func:`autoEts`.

**Other refusals.** Every fit refuses a missing or infinite value in *y*, a *y*
with more than one series, a *model* that is not one of the strings above, and
a setting outside its allowed values. A model with a season also needs a
*period* from 2 to 24.

**A search can stop short.** The likelihood of an ETS model can have several
peaks and flat stretches, and :func:`etsFit` searches from a few standard
starting points. It can stop well below the best fit of the model you name,
mostly on long seasonal series and on series that move over a wide range, such
as interest rates. ``result.converged`` = 1 does not rule this out. To check a
fit, also fit the same model without its trend or its season. If
``result.log_likelihood`` is far below that of the smaller model, the search
stopped short: use the smaller model, or :func:`autoEts`, which compares many
models. A fit can also stop short without showing this.

**Constant series.** A model fitted to a series whose values are all equal
can fit it exactly. Then the residuals and ``result.sigma2`` are 0,
``result.log_likelihood`` is +INF, the information criteria are -INF, and
:func:`etsForecast` gives an interval of zero width (no interval for
ETS(A,N,M), ETS(A,A,M) and ETS(A,Ad,M); see :func:`etsForecast`). For some
models and values the residuals end at the size of rounding error instead of
0, for example ETS(A,N,A) on 30 values of 0.1 or ETS(A,A,N) on 30 values of
2.3. Then ``result.sigma2`` is tiny but positive and the log-likelihood is
large but finite.

If the optimizer stops at *max_iters* before it converges,
:func:`etsFit` returns the fit with ``result.converged`` = 0 and
``result.status`` = 2, prints a warning such as ``etsFit: Warning: the
optimizer did not converge for ETS(AAN) within max_iters; the estimates
may be unreliable.`` and keeps it in ``result.status_message``. With
``on_error="return"`` the warning is not printed.

By default a refusal ends the program. With ``on_error="return"``,
:func:`etsFit` instead returns a result whose *status* is nonzero (1 for a
short series, 3 for a *model* the search leaves out, such as ``"AZM"``, 4 for data that are not positive, 6 for a missing value, 7 for a
setting outside its allowed values or a *y* with more than one series or a
string or category column) and whose *status_message* holds the message, so that a loop over many series can record the failure and
continue:

::

    result = etsFit(y, model="MNN", quiet=1, on_error="return");
    if result.status /= 0 and result.status /= 2;
        print result.status_message;
    endif;

These errors end the program even with ``on_error="return"``: an *on_error* other
than ``"stop"`` or ``"return"``, a *ctl* that is not an :class:`etsControl`
structure, and a structure given as the second argument, which is the period.

Library
-------
timeseries

Source
------
arima.src

.. seealso:: Functions :func:`etsControlCreate`, :func:`autoEts`, :func:`etsForecast`

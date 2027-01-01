autoArima
=========

Purpose
-------
Automatically select and fit an ARIMA, SARIMA, or ARIMAX model.

Format
------

.. function:: result = autoArima(y)
              result = autoArima(y, period)
              result = autoArima(y, 12, max_p=3, max_q=3, ic="bic")
              result = autoArima(y, period=12, ctl=ctl)
              result = autoArima(y, xreg=X, xreg_names=names)

   :param y: time series data. In a dataframe, the series must be a number
             column. The fit identifies a category or string column by name and
             reports its type. One date column may supply the time index.
   :type y: Nx1 vector

   :param period: Optional seasonal period, such as 12 for monthly data or 4
                  for quarterly data. Default = 0, which searches only
                  nonseasonal models.
   :type period: nonnegative integer scalar

   :param xreg: Optional exogenous regressors. The search fits regression
                models with ARIMA errors using the same regressors for every
                candidate. A category or string regressor is refused. Convert
                it to number columns first.
   :type xreg: NxM matrix

   :param xreg_names: Optional column names for *xreg*.
   :type xreg_names: Mx1 string array

   :param ctl: Optional :class:`arimaControl` structure containing search and
               estimation settings. A keyword given in the same call overrides
               the member of the same name, and *ctl* itself is not changed.
               Create one with :func:`arimaControlCreate`.

       .. include:: include/arimacontrol.rst

   :type ctl: struct

   :param lambda: Optional Box-Cox parameter. Supply a scalar for a fixed
                  transformation or ``"auto"`` to estimate it. If omitted,
                  *ctl.lambda* is used; its default disables Box-Cox.
   :type lambda: scalar or string

   :param level: Optional keyword, central mass of the coefficient bands *result.coef_bands*: one value, or an ascending vector for several bands, each strictly between 0 and 1. If omitted, *ctl.level* is used; its default is 0.95.
   :type level: scalar or vector

   :param quiet: Optional output control. Set to 1 to suppress the summary.
                 If omitted, *ctl.quiet* is used.
   :type quiet: scalar

   :param max_p: Optional keyword, largest AR order searched. Default = 5.
   :type max_p: nonnegative integer scalar

   :param max_q: Optional keyword, largest MA order searched. Default = 5.
   :type max_q: nonnegative integer scalar

   :param max_d: Optional keyword, largest regular differencing order. Default = 2.
   :type max_d: nonnegative integer scalar

   :param max_sp: Optional keyword, largest seasonal AR order searched. Default = 2.
   :type max_sp: nonnegative integer scalar

   :param max_sq: Optional keyword, largest seasonal MA order searched. Default = 2.
   :type max_sq: nonnegative integer scalar

   :param max_sd: Optional keyword, largest seasonal differencing order. Default = 1.
   :type max_sd: nonnegative integer scalar

   :param max_order: Optional keyword, largest total order p + q + sp + sq. The stepwise search tries nothing larger after its fixed starting models, which can themselves be larger (see Model Search); with ``stepwise=0`` no model exceeds it. Default = 5.
   :type max_order: nonnegative integer scalar

   :param ic: Optional keyword, the criterion that ranks the models: ``"aicc"``, ``"aic"`` or ``"bic"``. Default = ``"aicc"``.
   :type ic: string

   :param stepwise: Optional keyword, 1 for the stepwise search, 0 to compare every model within the limits (slower). Default = 1.
   :type stepwise: scalar

   :param method: Optional keyword, ``"css-ml"`` (conditional sum of squares for starting values, then maximum likelihood) or ``"ml"``. Default = ``"css-ml"``.
   :type method: string

   :param max_iters: Optional keyword, maximum optimizer iterations. Default = 1000.
   :type max_iters: scalar

   :param tol: Optional keyword, convergence tolerance. Default = 1e-8.
   :type tol: scalar

   :param on_error: Optional keyword, ``"stop"`` ends the program when the fit is refused; ``"return"`` returns the result with *result.status* and *result.status_message* set and prints no message. Default = ``"stop"``.
   :type on_error: string

   :return result: An :class:`arimaResult` structure containing:

       .. include:: include/arimaresult.rst

       A two-sided coefficient p-value that rounds to zero in double precision is returned as 0. The summary displays p-values below 0.001 as ``< 0.001``.

   :rtype result: struct

Model Search
------------

For nonseasonal data, ``autoArima(y)`` selects :math:`p`, :math:`d`, and
:math:`q`. Supplying *period* enables seasonal candidates and also selects
:math:`P`, :math:`D`, and :math:`Q`:

::

    nonseasonal = autoArima(y);
    monthly = autoArima(y, 12);

The search uses these stages:

1. For seasonal searches, the seasonal strength of the series selects
   :math:`D`. The series is split into trend, seasonal and remainder parts
   by STL, and the strength is :math:`\max(0, 1 - \mathrm{Var}(R) /
   \mathrm{Var}(S + R))` for seasonal part :math:`S` and remainder
   :math:`R`. A seasonal difference is taken when the strength exceeds
   0.64, up to *max_sd* times.
2. KPSS tests at the 5% level select the regular differencing order
   :math:`d`: the series (after any seasonal differencing) is differenced
   until the test no longer rejects stationarity, up to *max_d* times.
3. Candidate AR and MA orders are searched within their limits. A
   mean or drift is considered only when the model has at most one
   difference in total.
4. Models are ranked by *ic* (AICc by default). The best eligible model
   found by the search is returned.

The default stepwise search is faster than exhaustive enumeration, but it can
miss the model with the best *ic*: it moves from model to neighboring
model while the criterion improves and stops when no neighbor improves it.
On the packaged synthetic series ``airline_passengers_sim.csv`` with period 12 it
stops at (1,0,0)(1,1,0)[12] with drift, AICc 997.87, although
(1,0,1)(2,1,0)[12] with drift has AICc 989.91. Use ``stepwise=0`` to
evaluate every candidate within the order limits *max_p*, *max_q*,
*max_sp*, *max_sq* and *max_order*; that search finds 989.91
on this series.
The stepwise search starts from a few fixed models, the largest with
:math:`p=q=2` and :math:`P=Q=1` (each at most its own limit; :math:`p=q=1`
and :math:`P=Q=0` with fewer than 30 observations, or fewer than three full
periods in a seasonal search), whatever *max_order* is, and after that skips candidates with :math:`p+q+P+Q` above
*max_order*. So the selected model can exceed a small *max_order*; use
``stepwise=0`` for a strict limit.

On longer series (more than 150 observations) and in seasonal searches, the
candidates are usually ranked by a faster approximate score (a conditional
sum of squares put on the likelihood scale). :func:`autoArima` then refits
candidates by exact maximum likelihood in score order. If a refit fails
or is rejected, it tries the next candidate. *n_failed* and *n_rejected*
count failures and rejections during scoring only. Both can be zero even
when the first refit is rejected.

Two candidates with nearly equal scores
can therefore rank differently from their exact criteria. To compare a
particular model with the selected one, fit it with :func:`arimaFit` and
compare *result.aicc*; the comparison is meaningful only between models with
the same differencing orders.

The returned model is the same fit that :func:`arimaFit` gives for the
selected orders. If the search selects no seasonal terms, the result is a
nonseasonal model: *result.sorder* is empty and ``result.period = 0``, even
when *period* was supplied.

As in :func:`arimaFit`, every AR and MA coefficient of a candidate is kept
inside a limit just short of the nonstationary or noninvertible boundary, so
a candidate whose unconstrained maximum lies outside the limit is compared at
its best fit inside the limit. :func:`arimaFit` gives the size of the limit.

**Models with several AR and MA coefficients.** The search judges each
candidate by a fit from one start, so a candidate whose fit stops at a lower
peak can be passed over; the selected model is then fitted from the full set
of starting values, as :func:`arimaFit` does.

Data Requirements
-----------------

**Units.** The selected model does not depend on the units of *y*.
Multiplying the series by a positive constant :math:`c` leaves the selected
orders and the AR and MA coefficients unchanged. A mean, a drift,
regression coefficients, their standard errors and the residuals are
multiplied by :math:`c`; both variances
are multiplied by :math:`c^2`; and the log-likelihood changes by
:math:`-n^* \ln c`, where :math:`n^*` is the number of observations that
enter the likelihood. When a *lambda* is given or selected, the
transformation is applied first and the search then treats the transformed
series in the same way; a selected *lambda* does not depend on the units of
*y*. The units of a regressor do not matter either:
multiplying a column of *xreg* by a positive constant divides its
coefficient and standard error by that constant and changes nothing else.
The fit of a candidate model with a mean or a difference does not depend on
the level of a regressor either (see :func:`arimaFit`). One limit: the
search checks the regressors once before it starts, and it stops with the
message below when two columns both have a level of more than about a
million times their variation; subtract a constant from such columns first.

**Regressors that cannot be estimated.** The search stops with a message
when a column of *xreg* is zero, is removed by the selected differencing, or
is a linear combination of the earlier columns, for example::

    autoArima: column 2 of xreg cannot be estimated. It is zero or cannot
    be told apart from what the selected differencing (d=1, D=0) removes
    and the earlier xreg columns. Remove it, or subtract a constant from it
    if its level is very large relative to its variation.

**Missing values.** :func:`autoArima` does not accept missing values in *y*.
It stops with a message that names the first missing row, for example::

    autoArima: y has a missing value at row 10. Automatic model selection
    needs a complete series; fit a chosen order with arimaFit, which handles
    missing values, or fill the gaps first.

:func:`arimaFit` keeps each missing observation in its place in the
likelihood, so a chosen order can be fitted to a series with gaps.

**Constant series.** A series that is constant, or that becomes constant
after the differencing the search selects, has nothing for an ARIMA model to
estimate. :func:`autoArima` stops with::

    autoArima: the series is constant after differencing (d=0, D=0); there is
    nothing for an ARIMA model to estimate.

The message reports the differencing orders at which the series became
constant. With ``lambda="auto"`` the check uses the series as given, before a
transformation is chosen, as :func:`arimaFit` does. The search also stops
when a *lambda* it would compare makes the series constant after
differencing, and the message names that *lambda*, for example
``autoArima: with lambda 0 the series is constant after differencing; there
is nothing to estimate.`` for ``exp(0.1*seqa(1, 1, 40))``. The choice of
*lambda* compares the candidates through a model with one difference, so it
also stops when a *lambda* makes the series a straight line that the
selected differencing keeps, for example ``autoArima: with lambda 0 the series
is a straight line, so the automatic lambda choice is undefined; give a fixed
lambda.`` for the same series with ``max_d=0``.

**Short series.** At least 3 observations are required.

**Column types.** A category or string column as *y* or in *xreg* stops the
search with a message that names the column and its type.

By default these conditions end the program with the message. With
``on_error="return"``, :func:`autoArima` instead returns a result whose
*status* is nonzero and whose *status_message* holds the same text, so a loop
over many series can record the failure and continue::

    result = autoArima(y, quiet=1, on_error="return");
    if result.status /= 0 and result.status /= 2;
        print result.status_message;
    endif;

A *status* of 2 means that a model was returned but the optimizer did not
converge; the warning is then in *status_message* and, with
``on_error="return"``, is not printed. Invalid settings, such as a
negative *max_p* or an unknown *ic*, are refused in the same way
(status 7). A *ctl* that is not an :class:`arimaControl` structure, or an
*on_error* other than ``"stop"`` or ``"return"``, always ends the
program.

Controls, Results and Reproducibility
-------------------------------------

A keyword that is given overrides the *ctl* member of the same name; omitted
keywords use the control values. Automatic selection requires
``ctl.include="auto"``. The default search uses AICc, stepwise search,
maximum p/q of 5, d of 2, seasonal P/Q of 2, seasonal D of 1, and
``max_order=5``. The default method is CSS-ML, transformation is off,
maximum optimizer iterations are 1000, and tolerance is 1e-8.

Inspect *result.order*, *sorder*, *include_mean*, *method*, *lambda* and
*converged*. *n_candidates*, *n_failed* and *n_rejected* describe the search
that ran; the order in which candidates are tried and these counts are not
fixed and can change between releases.
*iterations* and *function_evaluations* describe the winning fit. The result
does not retain every requested search setting. Save the control structure
and explicit keywords with the complete result.

Examples
--------

Automatic Seasonal ARIMA
+++++++++++++++++++++++++

This interface example uses the packaged synthetic airline series. The
historical AirPassengers dataset is ``airpassengers.csv``, column ``value``.

::

    new;
    library timeseries;

    y = loadd(getGAUSSHome("pkgs/timeseries/examples/data/airline_passengers_sim.csv"),
        "passengers");

    // Search seasonal models with period 12.
    result = autoArima(y, 12);

Automatic Nonseasonal ARIMA
++++++++++++++++++++++++++++

::

    y = loadd(getGAUSSHome("pkgs/timeseries/examples/data/nile.csv"), "Flow");
    result = autoArima(y);

Use BIC or Exhaustive Search
++++++++++++++++++++++++++++

::

    result = autoArima(y, 12, ic="bic", stepwise=0);

Automatic ARIMAX
++++++++++++++++

::

    result = autoArima(y, xreg=X, xreg_names="CPI" $| "FFR");

Use :func:`arimaForecast` with future values of the regressors when forecasting
an automatically selected ARIMAX model.

Remarks
-------

Automatic search and fixed estimation are separate APIs. :func:`autoArima`
always searches; :func:`arimaFit` always fits the explicit scalar orders, with
omitted orders equal to zero. There is no negative-order sentinel for partial
search. To compare a particular candidate with the selected model, fit it
separately with :func:`arimaFit`.

Automatic selection determines the appropriate mean or drift for each
candidate. Consequently, *ctl.include* must remain ``"auto"`` for this
function. The constant is labeled ``"Mean"`` in *result.coefficient_names* when the
selected model has no differencing and ``"Drift"`` when it has any, ordinary
or seasonal. The estimation methods accepted by *method* are ``"css-ml"``
and ``"ml"``; matching is case-insensitive.

Standard errors are computed for the returned model from the observed
information matrix; see :func:`arimaFit`.

The residual and fitted vectors retain the same row count as *y*. Diffuse
non-likelihood rows are GAUSS missing values, so residual diagnostics operate
on the likelihood-relevant innovations.

References
----------

- Hyndman, R.J. and Y. Khandakar (2008). "Automatic time series forecasting: The forecast package for R." *Journal of Statistical Software*, 27(3).
- Kwiatkowski, D., P.C.B. Phillips, P. Schmidt, and Y. Shin (1992). "Testing the null hypothesis of stationarity against the alternative of a unit root." *Journal of Econometrics*, 54(1-3), 159-178.
- Wang, X., K.A. Smith, and R.J. Hyndman (2006). "Characteristic-based clustering for time series data." *Data Mining and Knowledge Discovery*, 13(3), 335-364.
- Cleveland, R.B., W.S. Cleveland, J.E. McRae, and I. Terpenning (1990). "STL: A seasonal-trend decomposition procedure based on loess." *Journal of Official Statistics*, 6(1), 3-73.

Library
-------
timeseries

Source
------
arima.src

.. seealso:: Functions :func:`arimaFit`, :func:`arimaForecast`, :func:`arimaControlCreate`, :func:`arimaResults`

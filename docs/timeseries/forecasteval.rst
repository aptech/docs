forecastEval
============

Purpose
-------
Pseudo out-of-sample forecast evaluation: refit each model at repeated start dates, forecast ahead, and compare the forecasts with what happened. Reports RMSE relative to a benchmark with Diebold-Mariano tests, mean error, band coverage and, on request, the CRPS and log score of each model's forecast distribution.

Format
------

.. function:: fe = forecastEval(y, models = "", train_end = "", h = 0, benchmark = "", window = "expanding", step = 1, period = 1, forecasts = {}, model_names = "", target = "", origins = {}, level = {0.68, 0.90}, dm = "hln", periods = {}, seed = 42, scores = "", quiet = 0)

   :param y: the data: one series, or a dataframe with named columns and an optional date column. Fitted VAR, BVAR, VECM and TVP-VAR-SV models find their variables in *y* by name.
   :type y: Nx1 vector or dataframe

   :param models: the models to evaluate: a string array of model specifications, each refitted on every selected variable alone (see Remarks); a :func:`varFit`, :func:`bvarFit`, :func:`vecmFit` or :func:`tvpSvFit` result; or several models made by :func:`forecastModel` and joined with ``|``.
   :type models: string array or struct

   :param train_end: end of the first estimation sample. For dated data, a GAUSS date string read as a point in time: ``"1920"`` is 1920-01-01, ``"2019-12"`` is 2019-12-01, ``"2019-Q4"`` is 2019-10-01, ``"2019-12-31"``. The first fit uses every observation dated on or before it. For undated data, a row number. The first estimation sample must contain at least three observations and leave at least one later observation to forecast. Some models require more training data.
   :type train_end: string or scalar

   :param h: largest forecast horizon.
   :type h: scalar

   :param benchmark: Optional keyword, specification of the benchmark model, or the name of a model in the list. A specification is fitted to each target variable alone and added to *models* if not already listed. Default = ``"naive"``, or ``"snaive"`` when *period* > 1.
   :type benchmark: string

   :param window: Optional keyword, ``"expanding"`` (refit on all data up to each origin) or ``"rolling"`` (keep the first sample's length). Default = ``"expanding"``.
   :type window: string

   :param step: Optional keyword, periods between start dates. Default = 1.
   :type step: scalar

   :param period: Optional keyword, seasonal period for ``"snaive"``, ``"autoArima"`` and ETS. For a fixed seasonal ARIMA, specify the period in the model string. Default = 1.
   :type period: scalar

   :param forecasts: Optional keyword, forecasts made elsewhere for one target: one row per start date and *h* columns per model. The start dates must be those implied by *train_end* and *step* (or *origins*). Use a missing value for an unavailable forecast. This excludes that start date for all models at that horizon. An infinite value stops the evaluation and the message identifies its location. If *benchmark* matches a name in *model_names*, the comparison uses the supplied forecasts for that model. Otherwise, :func:`forecastEval` computes the benchmark forecasts.
   :type forecasts: matrix

   :param model_names: Optional keyword, names of the *forecasts* models.
   :type model_names: string array

   :param target: Optional keyword, name of the variable to score, or a string array of names. Default = the variables of the first fitted model, or the series when *y* has one column.
   :type target: string or string array

   :param origins: Optional keyword, start dates given one by one instead of *train_end* and *step*: date strings for dated data, row numbers otherwise. Each is the last observation used. The first start date must include at least three training observations. The last must leave at least one later observation to forecast.
   :type origins: string array or vector

   :param level: Optional keyword, band levels whose coverage is reported. Values must be strictly between 0 and 1 and strictly ascending without repeats. Descending or repeated values are refused; the function does not sort them. Default = ``{ 0.68, 0.90 }``.

       forecastEval requests 68% and 90% band coverage by default for every model. Classical models (ARIMA, ETS) are scored at these levels, not at the 0.95 that :func:`arimaForecast` and :func:`etsForecast` use by default.

   :type level: vector

   :param dm: Optional keyword, Diebold-Mariano variant passed to :func:`dmTest`: ``"hln"``, ``"hac_hln_t"`` or ``"asymptotic"``. Default = ``"hln"``.
   :type dm: string

   :param periods: Optional keyword, sub-period reports: one row per period giving the first and last date forecast, for example ``{ "2010-Q1" "2014-Q4", "2015-Q1" "2019-Q4" }`` (row numbers for undated data). The point forecast accuracy and bias table is repeated for the dates forecast inside each period.
   :type periods: Qx2 string array or matrix

   :param seed: Optional keyword, random seed for BVAR and TVP-VAR-SV draws. At start date *i*, the fit and forecast each use *seed* + *i* - 1. A TVP-VAR-SV model requires a nonnegative seed. Default = 42.
   :type seed: scalar

   :param scores: Optional keyword, density scores to compute at every start date and horizon: ``"crps"``, ``"logscore"``, or both as ``{ "crps", "logscore" }``. Both are losses: lower is better. See **Density scores** below. Default = ``""`` (none).
   :type scores: string or string array

   :param quiet: Optional keyword, 1 to suppress progress, tables, and TVP-VAR-SV fit warnings about the fixed prior, stability and residual spread. Dropped-path warnings still print, and so does the estimated-prior warning when the smallest effective sample size is 400 or less or any effective sample size cannot be computed. Default = 0.
   :type quiet: scalar

   :return fe: An instance of a :class:`forecastEvalResult` structure (see below).
   :rtype fe: struct

Examples
--------

::

    new;
    library timeseries;

    nile = loadd(getGAUSSHome("pkgs/timeseries/examples/data/nile.csv"));

    // Stand at every year from 1920 to 1969, refit both models on the
    // data up to that year, forecast 1-5 years ahead, and compare with
    // the naive forecast (added automatically)
    fe = forecastEval(nile, { "ARIMA(0,1,1)", "ARIMA(1,1,1)" }, train_end="1920", h=5);

The output is:

::

    Forecast evaluation: Flow
    ================================================================================
    Initial sample       1871-1920
    Forecast origins     1920-1969 (50 annual)
    Estimation window    Expanding
    Benchmark            naive

    Point forecast accuracy and bias
    h   N  Model          RMSE  Ratio     DM p  Mean error  Bias p
    --------------------------------------------------------------
    1  50  naive         138.1  1.000        -        -1.6  0.9339
           ARIMA(0,1,1)  114.3  0.828   0.0264        -3.2  0.8441
           ARIMA(1,1,1)  112.9  0.818   0.0062        -1.7  0.9155

    2  49  naive         150.9  1.000        -        -2.8  0.8982
           ARIMA(0,1,1)  119.8  0.794   0.0037        -2.1  0.9136
           ARIMA(1,1,1)  116.8  0.774   0.0026        -0.1  0.9974

    3  48  naive         140.1  1.000        -        -5.5  0.8143
           ARIMA(0,1,1)  121.3  0.865   0.0404        -1.7  0.9389
           ARIMA(1,1,1)  116.9  0.834   0.0262         0.7  0.9715

    4  47  naive         159.2  1.000        -        -4.4  0.8692
           ARIMA(0,1,1)  128.5  0.807   0.0002        -0.7  0.9773
           ARIMA(1,1,1)  122.3  0.768  <0.0001         1.8  0.9362

    5  46  naive         164.7  1.000        -        -7.0  0.8122
           ARIMA(0,1,1)  130.1  0.790   0.0019         0.3  0.9897
           ARIMA(1,1,1)  123.6  0.750   0.0092         2.7  0.9092

    Prediction intervals
    h   N  Model         68% coverage  90% coverage
    -----------------------------------------------
    1  50  ARIMA(0,1,1)          82.0          96.0
           ARIMA(1,1,1)          80.0          98.0

    2  49  ARIMA(0,1,1)          81.6          98.0
           ARIMA(1,1,1)          81.6          98.0

    3  48  ARIMA(0,1,1)          77.1         100.0
           ARIMA(1,1,1)          79.2          97.9

    4  47  ARIMA(0,1,1)          76.6          95.7
           ARIMA(1,1,1)          78.7          97.9

    5  46  ARIMA(0,1,1)          80.4         100.0
           ARIMA(1,1,1)          80.4          97.8

    Coverage is the percentage of outcomes inside the prediction interval.

    h is years ahead. N counts matched outcomes.
    Ratio is RMSE relative to naive (below 1 is better).
    DM p tests equal squared loss against naive (Diebold-Mariano).
    Mean error averages actual minus forecast. Bias p tests zero mean error (Newey-West).

    Failed fits: none of 150

For pre-specified VAR and BVAR settings, a full-sample fit can supply the
model recipe; its coefficients are re-estimated at every start date. If you
choose settings from the data, use only the initial training sample for that
choice (see **Avoiding look-ahead** below):

::

    new;
    library timeseries;

    y = loadd(getGAUSSHome("pkgs/timeseries/examples/data/fred_qd_medium_dated.csv"));
    y = y[., "date" "gdp" "defl" "ffr"];

    // Set the models up as you would fit them on the full sample
    v = varFit(y, p=2, quiet=1);
    b = bvarFit(y, p=2, overall_tightness=0.2, lag1_prior_mean=0, quiet=1);

    // Refit both at every quarter from 2009Q4, forecast inflation (defl)
    // 1-4 quarters ahead, and compare with an autoregression
    models = forecastModel(v) | forecastModel(b, name="Minnesota BVAR");
    fe = forecastEval(
        y,
        models,
        target="defl",
        train_end="2009-Q4",
        h=4,
        benchmark="AR(bic)"
    );

The output is:

::

    Forecast evaluation: defl
    ================================================================================
    Initial sample       1960Q1-2009Q4
    Forecast origins     2009Q4-2019Q3 (40 quarterly)
    Estimation window    Expanding, refitted at each origin
    Benchmark            AR(bic)
    BVAR point forecast  Predictive mean

    Point forecast accuracy and bias
    h   N  Model             RMSE  Ratio    DM p  Mean error  Bias p
    ----------------------------------------------------------------
    1  40  AR(bic)         0.2291  1.000       -     -0.0243  0.5003
           VAR(2)          0.2269  0.990  0.6778     -0.0265  0.4574
           Minnesota BVAR  0.2242  0.979  0.3183     -0.0145  0.6820

    2  39  AR(bic)         0.2386  1.000       -     -0.0374  0.3569
           VAR(2)          0.2485  1.041  0.1979     -0.0502  0.2233
           Minnesota BVAR  0.2428  1.017  0.5550     -0.0289  0.4751

    3  38  AR(bic)         0.2367  1.000       -     -0.0555  0.1811
           VAR(2)          0.2413  1.019  0.2305     -0.0786  0.0542
           Minnesota BVAR  0.2298  0.971  0.1868     -0.0479  0.2268

    4  37  AR(bic)         0.2366  1.000       -     -0.0723  0.1164
           VAR(2)          0.2504  1.058  0.0269     -0.1086  0.0155
           Minnesota BVAR  0.2293  0.969  0.1066     -0.0687  0.1089

    Prediction intervals
    h   N  Model           68% coverage  90% coverage
    -------------------------------------------------
    1  40  AR(bic)                 77.5          90.0
           VAR(2)                  77.5          90.0
           Minnesota BVAR          82.5          90.0

    2  39  AR(bic)                 82.1          92.3
           VAR(2)                  79.5          89.7
           Minnesota BVAR          82.1          92.3

    3  38  AR(bic)                 84.2          97.4
           VAR(2)                  84.2          97.4
           Minnesota BVAR          84.2         100.0

    4  37  AR(bic)                 89.2         100.0
           VAR(2)                  91.9         100.0
           Minnesota BVAR          91.9         100.0

    Coverage is the percentage of outcomes inside the prediction interval.

    h is quarters ahead. N counts matched outcomes.
    Ratio is RMSE relative to AR(bic) (below 1 is better).
    DM p tests equal squared loss against AR(bic) (Diebold-Mariano).
    Mean error averages actual minus forecast. Bias p tests zero mean error (Newey-West).

    Failed fits: none of 120

Add ``scores=`` to judge the whole forecast distribution, not only the point
forecast. The second table adds CRPS and Log loss beside interval coverage.

::

    new;
    library timeseries;

    nile = loadd(getGAUSSHome("pkgs/timeseries/examples/data/nile.csv"));

    // Score the whole forecast distribution as well as the point forecast
    fe = forecastEval(
        nile,
        { "ARIMA(0,1,1)", "ARIMA(1,1,1)" },
        train_end="1920",
        h=5,
        scores={ "crps", "logscore" }
    );

The report ends with the interval and score table followed by a key to the columns.

::

    Prediction intervals and density scores
    h   N  Model         68% coverage  90% coverage  CRPS  Log loss
    ---------------------------------------------------------------
    1  50  ARIMA(0,1,1)          82.0          96.0  66.4     6.237
           ARIMA(1,1,1)          80.0          98.0  65.8     6.223

    2  49  ARIMA(0,1,1)          81.6          98.0  69.4     6.282
           ARIMA(1,1,1)          81.6          98.0  68.3     6.277

    3  48  ARIMA(0,1,1)          77.1         100.0  70.9     6.307
           ARIMA(1,1,1)          79.2          97.9  69.0     6.291

    4  47  ARIMA(0,1,1)          76.6          95.7  75.0     6.355
           ARIMA(1,1,1)          78.7          97.9  71.8     6.322

    5  46  ARIMA(0,1,1)          80.4         100.0  76.3     6.374
           ARIMA(1,1,1)          80.4          97.8  72.8     6.334

    Coverage is the percentage of outcomes inside the prediction interval.
    Log loss is minus the log predictive density at the outcome.
    Lower mean scores are better.
    Scores: normal density from each model's forecast standard error.

    h is years ahead. N counts matched outcomes.
    Ratio is RMSE relative to naive (below 1 is better).
    DM p tests equal squared loss against naive (Diebold-Mariano).
    Mean error averages actual minus forecast. Bias p tests zero mean error (Newey-West).

    Failed fits: none of 150

The naive benchmark has no forecast distribution, so it has no scores. The
ARIMA(1,1,1) model has the lower CRPS and log loss at every horizon, in line
with its lower RMSE. The CRPS is in the units of the data (here the river's
flow). The log score also depends on the units: multiplying the data by c
adds log c to every log score, so compare log scores only between models of
the same series in the same units.

Model specifications are strings, so a list can also be kept in a variable:

::

    string models = { "auto", "ETS", "AR(bic)" };
    fe = forecastEval(nile, models, train_end="1920", h=5);

VECM models
+++++++++++

A :func:`forecastModel` made from a :func:`vecmFit` result is refitted on the
training rows at each start date. Its levels lag order, cointegration rank,
Johansen deterministic case and seasonal frequency are held fixed; rank
selection is not repeated. A rank chosen using later observations can therefore
influence the evaluation. Choose the specification on the initial training
sample when the comparison must exclude that information.

Use ``forecastModel(fit, rank=0)`` for a VAR in differences with the same levels
lag order and seasonal dummies. Cases I/II have no deterministic term in the
differences; III/IV have a constant; V has a constant and trend. The forecasts
are cumulated to levels and scored against observed levels. All fitted models
find their variables in *y* by name and can be joined in the same model list.

For nested models, such as a VECM against its ``rank=0`` model or a VAR
against a smaller VAR, the DM test of whether the larger model is more
accurate has the wrong size: its nominal p-values for that one-sided
question are too large (Clark and McCracken 2001; Clark and West 2007).
TSMT offers no adjusted test for a VECM against rank zero:
the added levels regressor is I(1) under the null. The derivation of
:func:`cwTest` in Clark and West (RWP 05-05, section 3) assumes stationary predictors and applies to nested stationary
models, such as a VAR against a smaller VAR.
This issue is not limited to expanding estimation windows. A slightly
higher RMSE for the larger model can reflect estimation noise even when
it is the right model.

Centered seasonal dummies keep the calendar of the complete data in expanding
and rolling samples: data row 1 is season 1.
Consistently restarting the training and future seasonal calendar changes the
centered dummy basis, requiring no intercept shift and leaving levels forecasts
equal apart from numerical rounding.
Deterministic trends use the row
indices within each training sample and continue into its forecast period.
Each requested band level is computed from normal quantiles and levels forecast
standard errors using the fitted ML residual covariance. These intervals include
future shocks only. The predictive median equals the point forecast. Empirical
coverage is the observed share inside each band, rather than a guarantee of
nominal coverage. Too few observations or a native estimation failure produces
a failed fit and a message; evaluation continues at the later start dates.

For example, compare eight one-quarter forecasts of Danish money demand:

::

    new;
    library timeseries;
    string series_names = { "a", "b", "c", "d" };
    y = asMatrix(
        loadd(getGAUSSHome("pkgs/timeseries/examples/data/vecm_family_denmark.csv"))
    );
    y = asdf(y, series_names);
    fit = vecmFit(y, 1, p=2, det_case=2, season=4, quiet=1);
    struct forecastModel models;
    models = forecastModel(fit, name="VECM")
        | forecastModel(fit, rank=0, name="Differences");
    fe = forecastEval(
        y,
        models,
        train_end=47,
        h=1,
        benchmark="Differences",
        level={ 0.68, 0.90 }
    );

The output is:

::

    Forecast evaluation: a
    ================================================================================
    Initial sample       rows 1-47
    Forecast origins     rows 47-54 (8)
    Estimation window    Expanding, refitted at each origin
    Benchmark            Differences
    VECM settings        Fixed rank, lags, deterministic case and seasonals

    Point forecast accuracy and bias
    h  N  Model          RMSE  Ratio    DM p  Mean error  Bias p
    ------------------------------------------------------------
    1  8  Differences  0.0206  1.000       -      0.0001  0.9932
          VECM         0.0212  1.031  0.9272     -0.0120  0.0512

    Prediction intervals
    h  N  Model        68% coverage  90% coverage
    ---------------------------------------------
    1  8  Differences          87.5          87.5
          VECM                 62.5          87.5

    Coverage is the percentage of outcomes inside the prediction interval.

    h is periods ahead. N counts matched outcomes.
    Ratio is RMSE relative to Differences (below 1 is better).
    DM p tests equal squared loss against Differences (Diebold-Mariano).
    Mean error averages actual minus forecast. Bias p tests zero mean error (Newey-West).

    Failed fits: none of 16

    Forecast evaluation: b
    ================================================================================
    Initial sample       rows 1-47
    Forecast origins     rows 47-54 (8)
    Estimation window    Expanding, refitted at each origin
    Benchmark            Differences
    VECM settings        Fixed rank, lags, deterministic case and seasonals

    Point forecast accuracy and bias
    h  N  Model          RMSE  Ratio    DM p  Mean error  Bias p
    ------------------------------------------------------------
    1  8  Differences  0.0157  1.000       -     -0.0062  0.2190
          VECM         0.0171  1.090  0.6165     -0.0002  0.9796

    Prediction intervals
    h  N  Model        68% coverage  90% coverage
    ---------------------------------------------
    1  8  Differences          87.5         100.0
          VECM                 75.0         100.0

    Coverage is the percentage of outcomes inside the prediction interval.

    h is periods ahead. N counts matched outcomes.
    Ratio is RMSE relative to Differences (below 1 is better).
    DM p tests equal squared loss against Differences (Diebold-Mariano).
    Mean error averages actual minus forecast. Bias p tests zero mean error (Newey-West).

    Failed fits: none of 16

    Forecast evaluation: c
    ================================================================================
    Initial sample       rows 1-47
    Forecast origins     rows 47-54 (8)
    Estimation window    Expanding, refitted at each origin
    Benchmark            Differences
    VECM settings        Fixed rank, lags, deterministic case and seasonals

    Point forecast accuracy and bias
    h  N  Model          RMSE  Ratio    DM p  Mean error  Bias p
    ------------------------------------------------------------
    1  8  Differences  0.0067  1.000       -      0.0000  0.9887
          VECM         0.0068  1.010  0.9424      0.0016  0.4969

    Prediction intervals
    h  N  Model        68% coverage  90% coverage
    ---------------------------------------------
    1  8  Differences          62.5         100.0
          VECM                 75.0          87.5

    Coverage is the percentage of outcomes inside the prediction interval.

    h is periods ahead. N counts matched outcomes.
    Ratio is RMSE relative to Differences (below 1 is better).
    DM p tests equal squared loss against Differences (Diebold-Mariano).
    Mean error averages actual minus forecast. Bias p tests zero mean error (Newey-West).

    Failed fits: none of 16

    Forecast evaluation: d
    ================================================================================
    Initial sample       rows 1-47
    Forecast origins     rows 47-54 (8)
    Estimation window    Expanding, refitted at each origin
    Benchmark            Differences
    VECM settings        Fixed rank, lags, deterministic case and seasonals

    Point forecast accuracy and bias
    h  N  Model          RMSE  Ratio    DM p  Mean error  Bias p
    ------------------------------------------------------------
    1  8  Differences  0.0022  1.000       -     -0.0011  0.1098
          VECM         0.0020  0.883  0.7252      0.0005  0.4870

    Prediction intervals
    h  N  Model        68% coverage  90% coverage
    ---------------------------------------------
    1  8  Differences         100.0         100.0
          VECM                100.0         100.0

    Coverage is the percentage of outcomes inside the prediction interval.

    h is periods ahead. N counts matched outcomes.
    Ratio is RMSE relative to Differences (below 1 is better).
    DM p tests equal squared loss against Differences (Diebold-Mariano).
    Mean error averages actual minus forecast. Bias p tests zero mean error (Newey-West).

    Failed fits: none of 16

Remarks
-------

**Model specifications.** Each string is a recipe that is refitted at every
start date with only the data available then, on each target variable alone:

.. list-table::
   :widths: auto

   * - ``"ARIMA(p,d,q)"``, ``"ARIMA(p,d,q)(P,D,Q)[m]"``
     - Fixed orders, fitted by :func:`arimaFit`. A space between the two order groups is optional.
   * - ``"autoArima"`` or ``"auto"``
     - :func:`autoArima`, rerun at every start date.
   * - ``"autoETS"`` or ``"ETS"``
     - Automatic ETS selection at each start date.
   * - ``"ETS(A,N,N)"``
     - Fixed ETS specification (error A/M, trend N/A/Ad, season N/A/M).
   * - ``"naive"``
     - Last observed value (random walk).
   * - ``"drift"``
     - Last observed value plus *h* times the average change over the estimation sample (random walk with drift).
   * - ``"snaive"``
     - Value one season earlier (needs *period*).
   * - ``"mean"``
     - Mean of the estimation sample.
   * - ``"AR(bic)"``, ``"AR(p)"``
     - Autoregression with a constant. Specify a fixed lag order or let BIC select from 0 through ``min(max(4, 2 * period), n - 3)``, where *n* is the number of observations in the current training sample.

The entire model string must match one of the supported forms. For a
fixed seasonal ARIMA, include both order groups and the period, as in
``"ARIMA(0,1,1)(0,1,1)[12]"``. A space may separate the groups.
:func:`forecastEval` rejects ``"ARIMA(0,1,1)x(0,1,1)[12]"`` and
``"ARIMA(0,1,1)[12]"``, even with ``period=12``. Orders must be
nonnegative integers and the period must be a positive integer.

**Fitted VAR, BVAR and VECM models.** A :func:`varFit`, :func:`bvarFit` or
:func:`vecmFit` result
passed directly or through :func:`forecastModel` is a recipe: its lag order
and constant, a VAR's trend and residual covariance choice, a BVAR's
prior settings, and a VECM's rank, deterministic case and seasonal frequency
are kept, and the model is refitted on its own
variables at every start date. These are not re-chosen at each start date.
Models with user regressors (*xreg*) are not supported yet.

**Fitted TVP-VAR-SV models.** Pass a :func:`tvpSvFit` result directly or
through :func:`forecastModel`. Time one :func:`tvpSvFit` call on about as
many rows as the last start date uses. Multiply by the number of start
dates for a rough estimate of the total time. With an expanding window,
earlier fits usually take less time. A smaller *n_draws* carries over to
every refit.

Each start date runs a fresh chain with the original fit settings. The
training sample starts at the beginning of that window, so it moves with
a rolling window. Chain time depends on *n_burn* + *n_draws*. Each forecast
simulates ``floor(n_draws / keep_every)`` paths, one per kept draw, before
any are dropped. The draws are freed after each forecast.

With ``const=0``, a start date fails and is excluded when, at a fit date
in its window, the first variable and all lags of every variable are
exactly zero (for one series: ``p+1`` zeros in a row), unless
``volatility_offset`` is positive and ``exact_volatility_correction=0``.
The other start dates still run.

**Avoiding look-ahead.** Each refit uses observations only up to its start
date. Automatic ARIMA and ETS searches and the BIC lag choice run on that
training sample. A BVAR's prior residual variances are recomputed there from
``ar_p`` or ``ar_1`` only when no explicit ``residual_variances_values`` are
held in its settings. User-supplied values and values previously selected
with :func:`bvarChoose` or :func:`bvarPriorSelect` are reused unchanged.

Lag orders and prior settings, including selected tightness and explicit
residual variances, are not selected again at each start date. Choosing them
on the full sample can introduce look-ahead even though coefficients are
refitted. Choose them using data ending at the initial training cutoff, then
pass that fit to :func:`forecastModel`. This evaluates those fixed choices;
it does not evaluate a strategy that repeats prior selection at every origin.

**Common sample.** At each horizon all models are scored on the same start
dates: those where every model produced a forecast and the outcome exists.
The *N* column reports how many.

**What is scored.** Errors are actual minus forecast. For a BVAR, RMSE, mean
error and the Diebold-Mariano test use the mean of the predictive draws, and
MAE uses their median.

For a TVP-VAR-SV model, every point score uses the predictive median.
Every other model uses its point forecast for all point scores.

A BVAR made by :func:`forecastModel` with ``point="posterior_mean"`` is
instead forecast from its posterior-mean coefficients, iterated forward,
without draws (Banbura, Giannone and Reichlin 2010). RMSE, mean error and MAE all
use that forecast, and the model has no bands. Its memory and time do not
grow with the number of draws, which suits systems too large to simulate at
every start date. The printout names the models forecast this way, and
*model_points* in the result records it.

**Mean error.** The average of actual minus forecast at each horizon, with a test that it is zero:
the errors are regressed on a constant with a Newey-West standard error
(Bartlett weights, *h* - 1 lags) and a normal reference, as in the Bank of
England's forecast evaluation (Abiry et al. 2026).
With few forecast errors, this normal approximation can be poor.

**Band coverage.** The share of outcomes inside each band; an outcome on a
band edge counts as inside. BVAR and TVP-VAR-SV bands are quantiles of the predictive
draws; VAR, VECM, ARIMA and ETS bands are the models' own intervals (VAR and
VECM intervals include future shocks only and leave out coefficient
uncertainty). Naive, snaive, drift and mean forecasts
have no band, nor does a BVAR with ``point="posterior_mean"``.

**Density scores.** With *scores*, each forecast is also scored as a
distribution against the outcome. The continuous ranked probability score
(CRPS) is ``E|X - y| - E|X - X'|/2``, where X and X' are independent draws from
the forecast distribution and y is the outcome. It is in the units of the
data, and for a point forecast it reduces to the absolute error. The log score is minus the log of the forecast density at the
outcome. Both are lower for better forecasts and are averaged over the same
start dates as the RMSE.

ARIMA, AR, ETS, VAR and VECM forecasts are scored with a normal distribution
centred on the forecast with the forecast standard error, the distribution
behind their bands, using the closed forms in Gneiting and Raftery (2007). A
BVAR is scored from its draws at each start date: the CRPS from its
predictive draws, and the log score from its posterior draws, as the
average over those draws of the normal forecast density each one implies
(its conditional mean and *h*-step variance), as Krüger, Lerch,
Thorarinsdottir and Gneiting (2021) recommend. This keeps the tails of the
BVAR's forecast distribution, so an outcome far outside the simulated paths
is scored as the model's density says. Naive, snaive, drift and mean
forecasts, a BVAR with ``point="posterior_mean"``, *forecasts* models and
ETS models with additive errors and multiplicative seasons have no forecast
distribution and no scores. If an automatic ETS search picks such an ETS
model at a start date, that date's scores are missing. For TVP-VAR-SV,
*scores* leaves the CRPS and log score missing. The *model_densities*
field says which models are scored. A missing score on any date of the
common sample leaves that model's mean missing. The mean scores cover the
whole evaluation sample; *periods* does not split them.

The log score heavily penalizes an outcome in the far tail of a forecast
distribution; one such date can decide its mean. Check *log_score* for the
dates behind a large mean.

**Failed fits and forecasts** are recorded in *status* and *status_messages* and counted
separately for each model. A fit with status 2 did not converge, but its
forecast is still scored when the outcome and all models' forecasts are
available. The failure count excludes these fits.
A least-squares VAR refit can fail if the sample is too short or its design
is rank deficient. A Bayesian prior can support more coefficients per
equation than usable observations (Banbura, Giannone and Reichlin 2010).
The auxiliary VAR used for ``"minnesota_fixed"`` with ``fixed_covariance="var_diag"``
requires at least *p* + *K* + 1 training rows. With ``"var_full"`` it requires
*p* + *K* + *M*, where *K* is the number of regressors per equation and
*M* is the number of variables. A BVAR refit can be refused at a start date,
for example if a regression
used to estimate the prior scales is rank deficient. The evaluation records
the refusal in *status* and *status_messages* and excludes that date from
scoring.

**Diebold-Mariano test.** The DM p column compares each model with the benchmark using
:func:`dmTest` on squared errors, two-sided, with the horizon as *h*; the
default variant has the Harvey-Leybourne-Newbold correction. With only the
benchmark, the report omits the Ratio and DM p columns.
For nested models, such as a VECM against its ``rank=0`` model or a VAR
against a smaller VAR, the DM test of whether the larger model is more
accurate has the wrong size: its nominal p-values for that one-sided
question are too large (Clark and McCracken 2001; Clark and West 2007).
TSMT offers no adjusted test for a VECM against rank zero:
the added levels regressor is I(1) under the null. The derivation of
:func:`cwTest` in Clark and West (RWP 05-05, section 3) assumes stationary predictors and applies to nested stationary
models, such as a VAR against a smaller VAR.
This issue is not limited to expanding estimation windows. A slightly
higher RMSE for the larger model can reflect estimation noise even when
it is the right model.

Here a positive DM statistic means the model has higher observed squared
loss than the benchmark. For the larger model against its nested smaller
model, the statistic is shifted upward under the null, so a positive
statistic's nominal two-sided p-value is too small.

Central banks call this exercise pseudo out-of-sample forecast evaluation with
a recursive (expanding) or rolling window; Hyndman & Athanasopoulos
(*Forecasting: Principles and Practice*, 3rd ed., section 5.10) call it time
series cross-validation.

forecastEvalResult
++++++++++++++++++

Models are indexed 1..M in the order of *model_names* and targets 1..T in the
order of *targets*. Forecasts and errors are stored per model in blocks of *h*
columns: model *j* uses columns (j-1)h+1 to jh. Rows are stacked by target:
target *t* uses rows (t-1)O+1 to tO, one per start date. Summary tables have
one row per horizon, stacked by target the same way (rows (t-1)h+1 to th).
With one target the rows are just the start dates or horizons.

.. list-table::
   :widths: auto

   * - model_names
     - Mx1 string array, display names.
   * - specs
     - Mx1 string array, specifications ("" for fitted and *forecasts* models).
   * - model_kinds
     - Mx1 string array, ``"spec"``, ``"var"``, ``"bvar"``, ``"vecm"``, ``"tvpsv"`` or ``"user"``.
   * - model_points
     - Mx1 string array, how each BVAR was forecast: ``"predictive"`` (mean of the predictive draws) or ``"posterior_mean"`` (from the posterior-mean coefficients, no bands); "" for other models.
   * - benchmark
     - String, benchmark name.
   * - benchmark_index
     - Scalar, row of the benchmark in *model_names*.
   * - series_name
     - String, the first target. An unnamed single series uses ``"Y1"`` with a fitted model and an empty string with a specification or supplied forecasts.
   * - targets
     - Tx1 string array, the variables scored.
   * - origins
     - Ox1, row of the last observation used at each start date.
   * - origin_dates
     - Ox1 POSIX dates of those observations (empty if undated).
   * - freq
     - String, frequency of the date index ("" if undated).
   * - h, window, step, period, level, dm_variant, seed
     - The settings used (*step* is 0 when *origins* gave the start dates).
   * - actual
     - (TO) x h outcomes (missing beyond the data).
   * - forecasts, errors
     - (TO) x (hM) point forecasts scored by RMSE and mean error, and actual minus forecast.
   * - medians
     - (TO) x (hM) predictive medians, scored by MAE (equal to *forecasts* except for a BVAR).
   * - lower, upper
     - (TO) x (hML) band bounds, one wide table with every level side by side; level *l* uses columns (l-1)hM+1 to lhM (missing: no band). They are not a forecast's *bands* array.
   * - status
     - O x M: 0 fitted, 2 fitted without convergence (forecast retained), other values failed.
   * - status_messages
     - O x M failure messages and nonconvergence warnings (status 2). Entries are empty for status 0.
   * - n_used
     - (Th) x 1, start dates in the common sample at each horizon.
   * - rmse, mae
     - (Th) x M accuracy by horizon and model.
   * - ratio
     - (Th) x M RMSE relative to the benchmark.
   * - dm_stat, dm_p_value
     - (Th) x M Diebold-Mariano statistic and two-sided p-value against the benchmark (missing for the benchmark itself).
   * - mean_error, mean_error_p_value
     - (Th) x M average of actual minus forecast and the two-sided p-value of zero mean error.
   * - coverage
     - (Th) x (ML) share of outcomes inside the band; level *l* uses columns (l-1)M+1 to lM (missing: no band).
   * - scores
     - String array, the density scores computed (``"crps"``, ``"logscore"``; "" when none).
   * - model_densities
     - Mx1 string array, ``"normal"`` (scored from the forecast and its standard error), ``"draws"`` (a BVAR scored from its draws) or "" (no scores).
   * - crps, log_score
     - (TO) x (hM) score per start date and horizon, laid out as *errors* (missing when the model is not scored or the outcome is missing; empty when not requested).
   * - mean_crps, mean_log_score
     - (Th) x M mean score on the common sample (empty when not requested).
   * - period_bounds, period_labels
     - Qx2 first and last date forecast in each sub-period, and Qx1 labels (empty without *periods*).
   * - period_n_used, period_rmse, period_ratio, period_dm_p_value, period_mean_error, period_mean_error_p_value
     - The same tables on each sub-period, stacked by period, then target, then horizon: row ((q-1)T+(t-1))h+k.

References
----------

- Clark, T.E. and M.W. McCracken (2001). "Tests of equal forecast accuracy and encompassing for nested models." *Journal of Econometrics*, 105(1), 85-110.
- Clark, T.E. and K.D. West (2007). "Approximately normal tests for equal predictive accuracy in nested models." *Journal of Econometrics*, 138(1), 291-311. Stationarity: authors' working paper RWP 05-05, section 3, pp. 10-11 (`PDF <https://www.kansascityfed.org/documents/5368/pdf-RWP05-05.pdf>`_).
- Banbura, M., D. Giannone and L. Reichlin (2010). "Large Bayesian vector auto regressions." *Journal of Applied Econometrics*, 25(1), 71-92.
- Diebold, F.X. and R.S. Mariano (1995). "Comparing predictive accuracy." *Journal of Business & Economic Statistics*, 13(3), 253-263.
- Abiry, R., J. Hurley, P. Labonne, D. Latto, H. Li, A. Moreira, J. Oyegoke and S. Singh (2026). "Learning from forecast errors: the Bank's enhanced approach to forecast evaluation." Bank of England Macro Technical Paper No. 6.
- Gneiting, T. and A.E. Raftery (2007). "Strictly proper scoring rules, prediction, and estimation." *Journal of the American Statistical Association*, 102(477), 359-378.
- Harvey, D., S. Leybourne, and P. Newbold (1997). "Testing the equality of prediction mean squared errors." *International Journal of Forecasting*, 13(2), 281-291.
- Hyndman, R.J. and G. Athanasopoulos (2021). *Forecasting: Principles and Practice*, 3rd ed. OTexts.
- Krüger, F., S. Lerch, T. Thorarinsdottir and T. Gneiting (2021). "Predictive inference based on Markov chain Monte Carlo output." *International Statistical Review*, 89(2), 274-301.
- Newey, W.K. and K.D. West (1987). "A simple, positive semi-definite, heteroskedasticity and autocorrelation consistent covariance matrix." *Econometrica*, 55(3), 703-708.

Library
-------
timeseries

Source
------
forecast_eval.src

.. seealso:: Functions :func:`forecastModel`, :func:`dmTest`, :func:`cwTest`, :func:`fcScore`, :func:`crpsScore`, :func:`crpsEnsemble`, :func:`varFit`, :func:`bvarFit`, :func:`arimaFit`, :func:`autoArima`, :func:`etsFit`

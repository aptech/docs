.. _getting-started:

Getting Started
===============

Use four quarterly US series to compare a Bayesian VAR with a least-squares
VAR. Choose the lags using the first 100 quarters, evaluate the models on
the next 35 years, then forecast two years ahead with bands.

This is the short version of ``examples/workflows/bvar_first_forecast.e``
in the ``timeseries`` package. The accompanying guide
``bvar_first_forecast.md`` explains the results for all four series.

The Script
----------

::

    new;
    library timeseries;

    // Step 1: load the data and keep 1960Q1-2019Q4.
    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + unemployment + fed_funds");
    y = selif(data, between(data[., "date"], "1960", "2020", "left"));

    // Step 2: choose lags once on the first 100 quarters, through 1984Q4.
    cutoff = "1984-10-01";  // The quarterly dates mark the start of each quarter.
    train = selif(y, y[., "date"] .<= cutoff);
    lags = varLagSelect(train, 8);

    // Step 3: fit the initial BVAR. Center GDP growth's own first lag at 0
    // and each of the other series' own first lags at 1.
    prior_centers = { 0, 1, 1, 1 };
    bvar = bvarFit(
        train,
        p=lags.best_p,
        lag1_prior_mean=prior_centers,
        overall_tightness=0.2,
        quiet=1
    );
    call varFitInspect(bvar, name="BVAR(" $+ ntos(lags.best_p) $+ "), Minnesota prior");

    // Step 4: refit both models at each date, keeping the same lag order.
    ols_fit = varFit(train, p=lags.best_p, quiet=1);
    struct forecastModel models;
    models = forecastModel(ols_fit, name="VAR") | forecastModel(bvar, name="BVAR");
    fe = forecastEval(
        y,
        models,
        target="inflation",
        train_end=cutoff,
        h=4,
        benchmark="VAR",
        seed=42
    );

    // Step 5: choose lags again through 2019Q4 for the forward forecast only.
    final_lags = varLagSelect(y, 8, quiet=1);
    final_bvar = bvarFit(
        y,
        p=final_lags.best_p,
        lag1_prior_mean=prior_centers,
        overall_tightness=0.2,
        quiet=1
    );
    fc = bvarForecast(final_bvar, 8, seed=42);
    plotForecast(final_bvar, fc, history=40, output_dir=".");

The rest of this page goes through the five steps and what each prints.

Step 1: The Data
----------------

``us_macro_fred_qd.csv`` holds quarterly US data from the February 2026
vintage of the FRED-QD database of the Federal Reserve Bank of St. Louis. The
script keeps the 240 quarters from 1960Q1 to 2019Q4 and leaves the pandemic
years out. The data include later revisions. The exercise respects the
dates of the observations, but the values may differ from those available
to forecasters at the time.

.. list-table::
   :widths: 20 50 30
   :header-rows: 1

   * - Column
     - Meaning
     - Unit
   * - ``gdp_growth``
     - Growth of real GDP on the previous quarter
     - percent, annual rate
   * - ``inflation``
     - Change in the consumer price index on the previous quarter
     - percent, annual rate
   * - ``unemployment``
     - Unemployment rate
     - percent
   * - ``fed_funds``
     - Federal funds rate
     - percent

Keep the data as a dataframe with its ``date`` column: the functions below
use the column names in their tables and the dates in their forecasts.

Step 2: Choose the Lags
-----------------------

The dates mark the start of each quarter, so ``1984-10-01`` identifies
1984Q4. Use only the 100 quarters through that date to choose lags.
:func:`varLagSelect` compares orders one through eight on the same 92
observations after allowing for eight lags::

    VAR lag selection
    ================================================================================
    Selected lags:      3 (smallest AIC)

    Lags    AIC     BIC      HQ     FPE
    ------------------------------------
    1     1.068   1.616   1.289   2.910
    2     0.428   1.415*  0.826   1.538
    3     0.184*  1.610   0.760*  1.212*
    4     0.257   2.121   1.009   1.315
    5     0.309   2.611   1.238   1.407
    6     0.293   3.034   1.400   1.418
    7     0.328   3.508   1.611   1.517
    8     0.459   4.077   1.919   1.809

    * smallest of each criterion

AIC, HQ and FPE select three lags. BIC selects two. Both models use
the AIC choice (``lags.best_p``) throughout the evaluation. With four
variables and a constant, each equation has 13 coefficients.

Step 3: Fit the Bayesian VAR
----------------------------

A Bayesian VAR adds a prior that pulls the coefficients toward a simple model
and lets the data pull them away where the evidence is strong. The Minnesota
prior centers each variable's coefficient on its own first lag, and every
other coefficient on zero. ``lag1_prior_mean = { 0, 1, 1, 1 }`` sets that center to 0
for GDP growth, which moves around a stable mean, and to 1 (a random walk)
for inflation, unemployment and the funds rate, which drift.
``overall_tightness = 0.2`` sets how hard the prior pulls.

:func:`varFitInspect` summarizes the initial fit through 1984Q4::

    BVAR(3), Minnesota prior
    ================================================================================
    Sample:                1960Q1-1984Q4    Lags:                                  3
    Observations:                    100    Used after lags:                      97
    Intercept:                       yes    Regressors:                            0
    Coefficients:        13 per equation    Largest root:                     0.9288
    Stable:                          yes    Overall tightness:                   0.2
    Posterior draws:               5,000    Exogenous scale:                       1
    Seed:                             42

    Largest root and stability refer to the posterior-mean coefficients.

The largest root is below 1, so forecasts from the posterior-mean
coefficients settle down. To see the coefficient tables, call
:func:`bvarFit` without ``quiet=1``.

Step 4: Compare Inflation Forecasts
-----------------------------------

:func:`forecastEval` first forecasts 1985Q1 through 1985Q4 using data
through 1984Q4. It advances one quarter at a time, refitting both models
through each new date while keeping three lags and the same BVAR prior.
Only forecasts with an observed outcome by 2019Q4 count. This gives 140
comparisons one quarter ahead and 137 four quarters ahead::

    Forecast evaluation: inflation
    ================================================================================
    Initial sample       1960Q1-1984Q4
    Forecast origins     1984Q4-2019Q3 (140 quarterly)
    Estimation window    Expanding, refitted at each origin
    Benchmark            VAR
    BVAR point forecast  Predictive mean

    Point forecast accuracy and bias
    h    N  Model   RMSE  Ratio    DM p  Mean error  Bias p
    -------------------------------------------------------
    1  140  VAR    2.064  1.000       -      -0.163  0.3483
            BVAR   2.010  0.974  0.5577      -0.154  0.3631

    2  139  VAR    2.421  1.000       -      -0.221  0.3533
            BVAR   2.277  0.941  0.3139      -0.314  0.1441

    3  138  VAR    2.482  1.000       -      -0.290  0.2473
            BVAR   2.294  0.924  0.1299      -0.444  0.0493

    4  137  VAR    2.386  1.000       -      -0.489  0.0424
            BVAR   2.292  0.961  0.1451      -0.605  0.0062

    Prediction intervals
    h    N  Model  68% coverage  90% coverage
    -----------------------------------------
    1  140  VAR            68.6          90.0
            BVAR           72.9          90.7

    2  139  VAR            79.1          90.6
            BVAR           80.6          92.1

    3  138  VAR            76.8          90.6
            BVAR           85.5          92.8

    4  137  VAR            81.0          92.0
            BVAR           83.2          93.4

    Coverage is the percentage of outcomes inside the prediction interval.

    h is quarters ahead. N counts matched outcomes.
    Ratio is RMSE relative to VAR (below 1 is better).
    DM p tests equal squared loss against VAR (Diebold-Mariano).
    Mean error averages actual minus forecast. Bias p tests zero mean error (Newey-West).

    Failed fits: none of 280

The ratio divides the BVAR's root mean squared error (RMSE) by the VAR's.
The BVAR lowers inflation RMSE by about 2.6%, 5.9%, 7.6% and 3.9% at
horizons one through four. All four Diebold-Mariano p-values exceed 0.10.
The lower errors in this sample give little evidence of a lasting advantage.

The longer workflow simulates eight quarters per path. This example
simulates four. The simulated BVAR forecasts can differ slightly even
with the same seed and lag order.

Mean error averages the outcome minus the forecast. The second table
shows how often the outcome fell inside the 68% and 90% bands.
Omit ``target=`` to score all four variables. Add
``| forecastModel("AR(3)")`` to compare a separate three-lag
autoregression for each variable.

Step 5: Forecast
----------------

For the forecast from 2019Q4, all 240 quarters are available. Rerunning
:func:`varLagSelect` on ``y`` selects five lags by AIC. Fit a new BVAR
with that order and the same prior. This choice affects only the forward
forecast. :func:`bvarForecast` simulates 5,000 paths and reports their
medians and bands::

    BVAR forecast, 8 quarters ahead
    ================================================================================
    Point: predictive median of 5,000 simulated paths.
    Band: 68% equal-tailed quantiles of the same paths.

    Period  gdp_growth  Lower 68%  Upper 68%  inflation  Lower 68%  Upper 68%
    -------------------------------------------------------------------------
    2020Q1       3.184      0.401      5.961      2.286      0.443      4.063
    2020Q2       3.093      0.174      6.001      2.146     -0.066      4.387
    2020Q3       3.065      0.057      6.094      2.486      0.070      4.839
    2020Q4       2.777     -0.306      5.871      2.503      0.021      4.978
    2021Q1       2.875     -0.239      5.878      2.664      0.054      5.210
    2021Q2       2.735     -0.455      5.874      2.795      0.008      5.551
    2021Q3       2.754     -0.330      5.823      2.762     -0.059      5.614
    2021Q4       2.746     -0.361      5.823      2.835      0.024      5.722

    Period  unemployment  Lower 68%  Upper 68%  fed_funds  Lower 68%  Upper 68%
    ---------------------------------------------------------------------------
    2020Q1         3.612      3.387      3.841      1.709      0.896      2.531
    2020Q2         3.627      3.231      4.006      1.898      0.663      3.103
    2020Q3         3.661      3.109      4.194      2.038      0.546      3.601
    2020Q4         3.715      3.017      4.383      2.178      0.423      3.983
    2021Q1         3.770      2.938      4.574      2.294      0.281      4.347
    2021Q2         3.825      2.894      4.763      2.419      0.118      4.689
    2021Q3         3.901      2.859      4.926      2.494      0.003      4.982
    2021Q4         3.953      2.855      5.051      2.621     -0.072      5.304

The bands include both sources of uncertainty: the coefficients are not known
exactly, and future shocks are random. They are wide: two years ahead the 68%
band for GDP growth runs from -0.4% to 5.8%. The last observation used is
2019Q4.

:func:`plotForecast` writes the fan chart ``forecast.png`` to the working
directory, with the last ten years of data and the 68% and 90% bands.

The paths are simulated, so another ``seed`` gives slightly different
numbers. More paths (``n_draws`` in :func:`bvarFit`) make them steadier.

What to Change for Your Data
----------------------------

- Replace the file, the date range and the column list in step 1.
- Give each variable a prior center in step 3: 1 for series that drift
  (levels, rates), 0 for growth rates.
- Set ``cutoff`` in step 2 to the last date of your initial sample. Step 4
  uses the same date for ``train_end``. Choose the horizon (``h``) and
  the variable to score (``target``) there.

What's Next
-----------

.. list-table::
   :widths: 30 70

   * - **The full workflow**
     - ``examples/workflows/bvar_first_forecast.e`` and its guide add a look at the data, a shorter VAR, individual autoregressions, residual checks with :func:`varDiagnostics` and a discussion of every table.
   * - **How much shrinkage**
     - :func:`bvarPriorSelect` chooses the overall tightness by marginal likelihood; see ``examples/workflows/bvar_shrinkage_choice.e``.
   * - **Scenarios**
     - "What if the policy rate follows this path?" :func:`condForecast` and ``examples/workflows/conditional_scenarios.e``.
   * - **Structural shocks**
     - :func:`irfCompute` and :func:`signRestrictions`; see ``examples/workflows/svar_monetary_policy.e``.
   * - **One call**
     - :func:`bvarMacroForecast` chooses the lags and the tightness, fits and forecasts in one call.
   * - **Changing volatility**
     - :func:`bvarSvFit` fits a BVAR with stochastic volatility.
   * - **One series**
     - :func:`autoArima` or :func:`arimaFit`; see :ref:`getting-started-arima`.
   * - **Choosing a model**
     - See the :ref:`choosing-a-var-model` decision tree.

.. _getting-started:

Getting Started
===============

This page takes four quarterly US series through a complete forecasting
exercise: choose the lags, fit a Bayesian VAR, check it on quarters it had not
seen, and forecast two years ahead with bands. The script takes about 20
seconds to run.

It is the short version of the workflow example
``examples/workflows/bvar_first_forecast.e`` in the ``timeseries`` package
folder; the guide next to it, ``bvar_first_forecast.md``, explains every step
at length.

The Script
----------

::

    new;
    library timeseries;

    // Step 1: load the data and keep 1960Q1-2019Q4.
    data = loadd(getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv"));
    y = selif(
        data,
        data[., "date"] .>= "1960-01-01" .and data[., "date"] .<= "2019-10-01"
    );

    // Step 2: choose the number of lags.
    lags = varLagSelect(y, 8);

    // Step 3: fit the Bayesian VAR. The prior centers each variable's own
    // first lag at 0 for GDP growth and at 1 for the three persistent series.
    bvar = bvarFit(
        y,
        p=lags.best_p,
        lag1_prior_mean={ 0, 1, 1, 1 },
        overall_tightness=0.2,
        quiet=1
    );
    call varFitInspect(bvar, name="BVAR(" $+ ntos(lags.best_p) $+ "), Minnesota prior");

    // Step 4: check it on quarters it had not seen, against a least-squares VAR.
    ols_fit = varFit(y, p=lags.best_p, quiet=1);
    struct forecastModel models;
    models = forecastModel(ols_fit, name="VAR") | forecastModel(bvar, name="BVAR");
    fe = forecastEval(
        y,
        models,
        target="inflation",
        train_end="1984-Q4",
        h=4,
        benchmark="VAR",
        seed=42
    );

    // Step 5: forecast two years ahead and draw the fan chart.
    fc = bvarForecast(bvar, 8, seed=42);
    plotForecast(bvar, fc, history=40, output_dir=".");

The rest of this page goes through the five steps and what each prints.

Step 1: The Data
----------------

``us_macro_fred_qd.csv`` holds quarterly US data from the February 2026
vintage of the FRED-QD database of the Federal Reserve Bank of St. Louis. The
script keeps the 240 quarters from 1960Q1 to 2019Q4 and leaves the pandemic
years out.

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

:func:`varLagSelect` fits a VAR with one to eight lags and compares them::

    VAR lag selection
    ================================================================================
    Selected lags:      5 (smallest AIC)

    Lags     AIC     BIC       HQ      FPE
    ---------------------------------------
    1     -0.108   0.189    0.012   0.8977
    2     -0.496   0.039*  -0.280   0.6091
    3     -0.670   0.103   -0.358*  0.5120
    4     -0.636   0.374   -0.229   0.5300
    5     -0.720*  0.528   -0.216   0.4879*
    6     -0.720   0.766   -0.120   0.4886
    7     -0.711   1.013   -0.016   0.4939
    8     -0.654   1.307    0.137   0.5241

    * smallest of each criterion

AIC picks five lags, BIC two and HQ three. The script uses AIC's five
(``lags.best_p``). With four variables that is 21 coefficients per equation,
which is where a prior starts to help.

Step 3: Fit the Bayesian VAR
----------------------------

A Bayesian VAR adds a prior that pulls the coefficients toward a simple model
and lets the data pull them away where the evidence is strong. The Minnesota
prior centers each variable's coefficient on its own first lag, and every
other coefficient on zero. ``lag1_prior_mean = { 0, 1, 1, 1 }`` sets that center to 0
for GDP growth, which moves around a stable mean, and to 1 (a random walk)
for inflation, unemployment and the funds rate, which drift.
``overall_tightness = 0.2`` sets how hard the prior pulls; it is the common
default.

:func:`varFitInspect` prints a summary of the fit::

    BVAR(5), Minnesota prior
    ================================================================================
    Sample:                1960Q1-2019Q4    Lags:                                  5
    Observations:                    240    Used after lags:                     235
    Intercept:                       yes    Regressors:                            0
    Coefficients:        21 per equation    Largest root:                     0.9614
    Stable:                          yes    Overall tightness:                   0.2
    Posterior draws:               5,000    Exogenous scale:                       1
    Seed:                             42

    Largest root and stability refer to the posterior-mean coefficients.

A largest root below 1 means the fitted model is stable: its forecasts settle
down instead of exploding. To see the coefficient tables, call
:func:`bvarFit` without ``quiet=1``.

Step 4: Check It on Quarters It Had Not Seen
--------------------------------------------

:func:`forecastEval` stands at every quarter from 1984Q4 to 2019Q3, refits
each model on the data up to that quarter, forecasts the next four quarters,
and compares the forecasts with what happened. Here the BVAR is compared
with a least-squares VAR with the same five lags, for inflation::

    Pseudo out-of-sample forecast evaluation: inflation
    ================================================================================
    Estimation samples: 1960Q1-1984Q4 (first), expanding to 1960Q1-2019Q3; 140 start dates
    Models refitted at every start date; lag order and prior settings held as given.
    BVAR forecasts scored at the mean of the predictive draws.
    RMSE relative to VAR (below 1 is better).
    Diebold-Mariano test vs VAR: * 10%  ** 5%  *** 1%

    Horizon  VAR RMSE  BVAR  Obs
    ----------------------------
    1           2.054  0.97  140
    2           2.368  0.95  139
    3           2.383  0.96  138
    4           2.408  0.95  137

The BVAR column is the BVAR's root mean squared error divided by the VAR's:
0.95 means errors 5% smaller. The prior helps at every horizon, by about 3%
one quarter ahead and about 5% beyond. No star follows these numbers, so the
Diebold-Mariano test does not separate the two models at the 10% level: the
gain is steady but small next to the noise in 140 overlapping forecasts.

The function prints two more tables for each variable: the average error
(actual minus forecast), and how often the outcome fell inside the 68% and
90% bands. Leave out ``target=`` to score all four variables, and add more
models with ``|``; ``"AR(bic)"`` adds a one-variable autoregression as a
yardstick.

Step 5: Forecast
----------------

:func:`bvarForecast` simulates 5,000 future paths from the fitted model and
reports their medians and bands::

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
band for GDP growth runs from -0.4% to 5.8%. These are forecasts made with
data to the end of 2019; they know nothing of 2020.

:func:`plotForecast` writes the fan chart ``forecast.png`` to the working
directory, with the last ten years of data and the 68% and 90% bands.

The paths are simulated, so another ``seed`` gives slightly different
numbers; more paths (``n_draws`` in :func:`bvarFit`) make them steadier.

What to Change for Your Data
----------------------------

- Replace the file, the date range and the column list in step 1.
- Give each variable a prior center in step 3: 1 for series that drift
  (levels, rates), 0 for growth rates.
- Set the first start date (``train_end``), the horizon (``h``) and the
  variable to score (``target``) in step 4.

What's Next
-----------

.. list-table::
   :widths: 30 70

   * - **The full workflow**
     - ``examples/workflows/bvar_first_forecast.e`` and its guide add a look at the data, a third model, residual checks with :func:`varDiagnostics` and a discussion of every table.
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

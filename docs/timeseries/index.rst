GAUSS Time Series
==================

A comprehensive time series analysis package for GAUSS, covering ARIMA/SARIMA,
VAR/BVAR with stochastic volatility, structural identification, forecasting,
and forecast evaluation.

Description
-----------

**GAUSS Time Series** brings time series estimation and forecasting into a single product.
It provides:

- **Univariate models:** ARIMA, SARIMA, ARIMAX with automatic order selection
- **Exponential smoothing:** ETS model selection, fitting, forecasting, and diagnostics
- **Volatility:** GARCH and GJR-GARCH with normal or Student's t errors, AR terms and regressors in the mean, and variance forecasts
- **Vector autoregression:** OLS VAR, Bayesian VAR (Minnesota prior), BVAR with stochastic volatility
- **Cointegration:** Johansen rank tests, vector error correction models, restriction tests, forecasts and impulse responses
- **Structural identification:** Cholesky IRF, generalized IRF, sign-restricted SVAR
- **Structural stability:** Rolling regression, coefficient plots and the Chow forecast test
- **Forecasting:** Point, density, and conditional (scenario) forecasts
- **Model comparison:** Marginal likelihood, Diebold-Mariano test, Model Confidence Set
- **Diagnostics:** MCMC convergence (R-hat, ESS), forecast calibration (PIT)

Installation
------------

Please `contact us <https://www.aptech.com/contact-us>`_ for pricing and installation information.

GAUSS Time Series 5 requires GAUSS 27 or higher.

Usage::

    library timeseries;

Commands
--------

ARIMA / Univariate
+++++++++++++++++++

.. list-table::
   :widths: auto

   * - :func:`arimaFit`
     - Fit a fixed ARIMA, SARIMA, or ARIMAX specification.
   * - :func:`autoArima`
     - Automatically select and fit an ARIMA, SARIMA, or ARIMAX model.
   * - :func:`arimaForecast`
     - Generate h-step-ahead forecasts with prediction intervals.
   * - :func:`arimaControlCreate`
     - Create control structure with default settings.
   * - :func:`arimaResults`
     - Reprint estimation summary table.
   * - :func:`arimaDiagnostics`
     - Return Ljung-Box, Jarque-Bera and residual ACF diagnostics.
   * - :func:`tsDisplay`
     - Plot a series with its ACF and PACF.
   * - :func:`stationarityTests`
     - Report a conclusion at 5% for ADF, KPSS and optional PP in one table.
   * - :func:`adfTest`
     - Augmented Dickey-Fuller unit-root test.
   * - :func:`ppTest`
     - Phillips-Perron unit-root test with Bartlett bandwidth correction.
   * - :func:`kpssTest`
     - Test stationarity around a constant or a linear trend.
   * - :func:`engleGrangerTest`
     - Residual test for cointegration among I(1) series.
   * - :func:`dfglsTest`
     - Dickey-Fuller GLS unit-root test with modified AIC lag selection.

ETS / Exponential Smoothing
+++++++++++++++++++++++++++

.. list-table::
   :widths: auto

   * - :func:`autoEts`
     - Automatically select and fit a supported ETS model by AICc.
   * - :func:`etsFit`
     - Fit a fixed or semi-automatic ETS(error, trend, season) specification.
   * - :func:`etsForecast`
     - Generate forecasts from a fitted ETS model.
   * - :func:`etsResults`
     - Reprint the ETS estimation summary.
   * - :func:`etsDiagnostics`
     - Compute residual diagnostics for a fitted ETS model.

GARCH / Volatility
+++++++++++++++++++

.. list-table::
   :widths: auto

   * - :func:`garchFit`
     - Fit a GARCH(p,q) or GJR-GARCH(1,1) model with normal or Student's t errors, and AR terms or regressors in the mean.
   * - :func:`garchForecast`
     - Forecast the conditional variance, volatility and mean after the last observation.
   * - :func:`garchControlCreate`
     - Create :class:`garchControl` with defaults.
   * - :func:`garchResults`
     - Reprint the summary of a GARCH fit.
   * - :func:`garchDiagnostics`
     - ARCH-LM and sign-bias tests on the standardized residuals.

VAR Estimation
+++++++++++++++

.. list-table::
   :widths: auto

   * - :func:`varFit`
     - Fit VAR(p) by OLS with stability diagnostics.
   * - :func:`bvarFit`
     - Fit Bayesian VAR with the conjugate Minnesota prior.
   * - :func:`tvpSvFit`
     - Fit a time-varying-parameter VAR with stochastic volatility.
   * - :func:`bvarSvFit`
     - Fit BVAR with stochastic volatility and optional SSVS variable selection.
   * - :func:`varLagSelect`
     - Select lag order by AIC, BIC, Hannan-Quinn, or FPE.
   * - :func:`bvarPriorInspect`
     - Inspect a Minnesota prior with an explicit lag order in the control.
   * - :func:`bvarPriorSelect`
     - Optimize Minnesota hyperparameters via marginal likelihood (GLP 2015).
   * - :func:`bvarChoose`
     - Mark a prior setting to be chosen by the prior search.

Cointegration and VECM
+++++++++++++++++++++++

.. list-table::
   :widths: auto

   * - :func:`johansenTest`
     - Johansen trace and maximum-eigenvalue tests for the number of cointegrating relations.
   * - :func:`vecmFit`
     - Fit a vector error correction model with a chosen cointegrating rank by maximum likelihood.
   * - :func:`vecmAuto`
     - Select the cointegrating rank with the Johansen test, then fit the VECM.
   * - :func:`vecmResults`
     - Reprint the summary of a fitted VECM.
   * - :func:`vecmGamma`
     - Extract the short-run coefficient matrix of one lagged difference.
   * - :func:`vecmForecast`
     - Forecast the levels of the series from a VECM, with prediction intervals.
   * - :func:`irfCompute`
     - Impulse responses of the levels from a VECM (Cholesky or generalized).
   * - :func:`vecmToVar`
     - Write a fitted VECM as a VAR in levels.
   * - :func:`vecmBetaTest`
     - Likelihood ratio test of linear restrictions on the cointegrating vectors.
   * - :func:`vecmAlphaTest`
     - Likelihood ratio test of joint weak exogeneity for a chosen set of variables.
   * - :func:`vecmBootstrap`
     - Wild bootstrap of the Johansen trace test for a chosen rank.

Forecasting
++++++++++++

.. list-table::
   :widths: auto

   * - :func:`varForecast`
     - Point forecasts with confidence intervals from VAR.
   * - :func:`bvarForecast`
     - Posterior predictive forecasts with credible bands.
   * - :func:`bvarMacroForecast`
     - Run the standard reduced-form macro BVAR forecasting workflow.
   * - :func:`printForecast`
     - Print forecast output from a workflow result or forecast result.
   * - :func:`bvarMacroForecastPrint`
     - Compatibility alias for workflow forecast printing.
   * - :func:`tvpSvForecast`
     - Simulated predictive density forecasts from a time-varying-parameter VAR.
   * - :func:`bvarSvForecast`
     - Density forecasts from SV-BVAR with time-varying volatility.
   * - :func:`condForecast`
     - Scenario forecasts: the forecast given assumed future values.
   * - :func:`scenarioCompare`
     - Two scenarios on the same model, with the difference and its bands.
   * - :func:`scenarioPath`
     - Build a scenario path by variable name.

Impulse Responses & Structural Analysis
++++++++++++++++++++++++++++++++++++++++

.. list-table::
   :widths: auto

   * - :func:`irfCompute`
     - Impulse responses from VAR, BVAR, SV-BVAR and TVP-VAR-SV fits: Cholesky, generalized, sign-restricted or long-run identification, with posterior bands; TVP-VAR-SV responses by date, with per-draw date comparisons.
   * - :func:`signRestrictions`
     - Build a table of sign and zero restrictions for :func:`irfCompute`.
   * - :func:`fevdCompute`
     - Forecast error variance decomposition.
   * - :func:`hdCompute`
     - Historical decomposition into structural shock contributions.

SVAR Identification
++++++++++++++++++++

.. list-table::
   :widths: auto

   * - :func:`signRestrictions`
     - Sign and zero restrictions on impulse responses, by variable and shock name.
   * - :func:`svarControlCreate`
     - Narrative restrictions and the rotation sampler choice for sign identification.

Diagnostics
++++++++++++

.. list-table::
   :widths: auto

   * - :func:`varDiagnostics`
     - Residual checks of a least-squares VAR fit: portmanteau and LM autocorrelation tests, normality, multivariate and per-equation ARCH-LM.
   * - :func:`varFitInspect`
     - Summary of a VAR, VECM or Bayesian VAR fit: sample, lags, largest companion root and stability, with an optional coefficient table and residual summary.
   * - :func:`vecmDiagnostics`
     - Residual checks of a VECM fit: portmanteau and LM autocorrelation tests, normality, multivariate and per-equation ARCH-LM.
   * - :func:`ljungBoxTest`
     - Ljung-Box test of autocorrelation in one or more series.
   * - :func:`mcmcDiagnostics`
     - Sampler convergence of a stochastic-volatility BVAR (R-hat, effective sample size, acceptance rates).
   * - :func:`mcmcDiagnosticsPrint`
     - Reprint an mcmcDiagnostics summary.
   * - :func:`grangerTest`
     - Granger causality F-test.

Structural Stability
++++++++++++++++++++

.. list-table::
   :widths: auto

   * - :func:`rollingOls`
     - Estimate a regression over moving windows or samples that grow from either end.
   * - :func:`plotCoefPaths`
     - Plot selected regression coefficients over time with pointwise confidence bands.
   * - :func:`chowForecastTest`
     - Test whether a regression fitted through a chosen date or row holds over the remaining observations.

Forecast Evaluation
++++++++++++++++++++

.. list-table::
   :widths: auto

   * - :func:`forecastEval`
     - Pseudo out-of-sample evaluation: refit at repeated origins, RMSE relative to a benchmark with Diebold-Mariano tests.
   * - :func:`fcScore`
     - Compute scoring rules (RMSE, MASE, sMAPE).
   * - :func:`dmTest`
     - Diebold-Mariano test for equal predictive ability.
   * - :func:`mzTest`
     - Mincer-Zarnowitz test of forecast efficiency.
   * - :func:`forecastCompare`
     - One variable's forecasts from a VAR and two Bayesian VARs side by side.
   * - :func:`crpsScore`
     - Mean CRPS of normal forecasts.
   * - :func:`crpsEnsemble`
     - CRPS of each forecast given as draws.
   * - :func:`logScoreEnsemble`
     - Log score of each forecast given as draws.
   * - :func:`cwTest`
     - Clark-West test for nested model comparison.
   * - :func:`mcsTest`
     - Model Confidence Set (Hansen, Lunde & Nason 2011).
   * - :func:`pitTest`
     - PIT calibration tests (KS, chi-squared, Berkowitz).
   * - :func:`pitHistogram`
     - PIT histogram bin counts.

Utilities
++++++++++

.. list-table::
   :widths: auto

   * - :func:`varCompanion`
     - Extract companion matrix, eigenvalues, and stability indicator.
   * - :func:`coefTable`
     - Coefficient table of a VAR, BVAR, ARIMA or ETS fit as a dataframe.
   * - :func:`bandTable`
     - One variable's centre and bands, from a forecast, coefficient bands or responses.
   * - :func:`varResults`
     - Reprint estimation summary for any result type.
   * - :func:`stlDecompose`
     - Seasonal-Trend decomposition via LOESS (STL).
   * - :func:`fcMetrics`
     - Compute RMSE, MASE, and sMAPE.

Plotting
+++++++++

.. list-table::
   :widths: auto

   * - :func:`plotForecast`
     - History and forecast with shaded bands, for ARIMA, ETS, VAR, VECM, BVAR, SV and GARCH fits.
   * - :func:`plotFevd`
     - Stacked variance shares by shock, one panel per variable.
   * - :func:`plotHd`
     - Effect of each shock on each variable over time, as stacked bars.
   * - :func:`plotIrf`
     - Impulse response grid, with credible bands for posterior results.
   * - :func:`plotResiduals`
     - Residual series, autocorrelations and histogram of a fitted model.
   * - :func:`plotScenarioCompare`
     - Forecast paths under two scenarios or the expected difference between them.
   * - :func:`plotStl`
     - STL decomposition: data, trend, seasonal, remainder.
   * - :func:`plotVarInputs`
     - Observed series in separate panels with optional units and a marker at the sample end.

Control Structure Creators
+++++++++++++++++++++++++++

.. list-table::
   :widths: auto

   * - :func:`varControlCreate`
     - Create :class:`varControl` with defaults.
   * - :func:`bvarControlCreate`
     - Create :class:`bvarControl` with defaults.
   * - :func:`bvarSvControlCreate`
     - Create :class:`bvarSvControl` with defaults.
   * - :func:`svForecastControlCreate`
     - Create :class:`svForecastControl` with defaults.
   * - :func:`svarControlCreate`
     - Create :class:`svarControl` with defaults.
   * - :func:`etsControlCreate`
     - Create :class:`etsControl` with defaults.
   * - :func:`vecmControlCreate`
     - Create :class:`vecmControl` with defaults.
   * - :func:`garchControlCreate`
     - Create :class:`garchControl` with defaults.

.. toctree::
    :maxdepth: 1
    :hidden:
    :caption: Guides

    getting-started
    getting-started-arima
    choosing-a-var-model
    textbook-mapping
    getting-started-bvar-forecast
    getting-started-ets
    getting-started-vecm
    garch-from-tsmt

.. toctree::
    :maxdepth: 1
    :hidden:
    :caption: ARIMA

    autoarima
    arimafit
    arimaforecast
    arimacontrolcreate
    arimaresults
    arimadiagnostics
    arimafcscore
    arimacompare
    tsdisplay
    stationaritytests
    adftest
    pptest
    kpsstest
    englegrangertest
    dfglstest

.. toctree::
    :maxdepth: 1
    :hidden:
    :caption: ETS

    autoets
    etsfit
    etsforecast
    etscontrolcreate
    etsresults
    etsdiagnostics

.. toctree::
    :maxdepth: 1
    :hidden:
    :caption: GARCH

    garchfit
    garchforecast
    garchcontrolcreate
    garchresults
    garchdiagnostics

.. toctree::
    :maxdepth: 1
    :hidden:
    :caption: VAR Estimation

    varfit
    bvarfit
    bvarsvfit
    tvpsvfit
    varlagselect
    bvarpriorselect
    bvarpriorinspect
    bvarchoose
    varcontrolcreate
    bvarcontrolcreate
    bvarsvcontrolcreate

.. toctree::
    :maxdepth: 1
    :hidden:
    :caption: Cointegration / VECM

    johansentest
    vecmfit
    vecmauto
    vecmcontrolcreate
    vecmresults
    vecmgamma
    vecmforecast
    vecmtovar
    vecmbetatest
    vecmalphatest
    vecmbootstrap

.. toctree::
    :maxdepth: 1
    :hidden:
    :caption: Forecasting

    varforecast
    bvarforecast
    bvarmacroforecast
    printforecast
    bvarmacroforecastprint
    bvarsvforecast
    tvpsvforecast
    condforecast
    scenariocompare
    scenariopath
    svforecastcontrolcreate

.. toctree::
    :maxdepth: 1
    :hidden:
    :caption: IRF / FEVD / HD

    irfcompute
    fevdcompute
    hdcompute

.. toctree::
    :maxdepth: 1
    :hidden:
    :caption: SVAR

    signrestrictions
    svarcontrolcreate

.. toctree::
    :maxdepth: 1
    :hidden:
    :caption: Diagnostics

    vardiagnostics
    varfitinspect
    vecmdiagnostics
    ljungboxtest
    mcmcdiagnostics
    mcmcdiagnosticsprint
    grangertest

.. toctree::
    :maxdepth: 1
    :hidden:
    :caption: Structural Stability

    rollingols
    plotcoefpaths
    chowforecasttest

.. toctree::
    :maxdepth: 1
    :hidden:
    :caption: Forecast Evaluation

    forecasteval
    forecastmodel
    fcscore
    forecastcompare
    crpsscore
    crpsensemble
    logscoreensemble
    mztest
    dmtest
    cwtest
    mcstest
    pittest
    pithistogram

.. toctree::
    :maxdepth: 1
    :hidden:
    :caption: Utilities

    varcompanion
    coeftable
    bandtable
    varresults
    stldecompose
    fcmetrics

.. toctree::
    :maxdepth: 1
    :hidden:
    :caption: Plotting

    plotforecast
    plotfevd
    plothd
    plotirf
    plotresiduals
    plotscenariocompare
    plotstl
    plotvarinputs

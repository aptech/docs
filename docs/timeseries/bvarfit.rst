bvarFit
=======

Purpose
-------
Fit a Bayesian VAR with a Minnesota prior and either a random or fixed error covariance.

Format
------

.. function:: fit = bvarFit(y, p={}, const={}, xreg={}, quiet={}, ctl={}, dates={}, freq="", lag1_prior_mean={}, overall_tightness={}, lag_decay={}, soc_tightness={}, sur_tightness={}, exogenous_scale={}, residual_variances={}, residual_variances_values={}, choose_by={}, prior={}, n_draws={}, seed={}, level={}, fixed_covariance={}, cross_tightness={}, sigma_prior_df={}, on_error={})

   :param y: the data, one column per variable. A dataframe's column names label the output; a single date-typed column is used as the time index and left out of the model. A matrix's variables are labeled "Y1", "Y2", ...

             With ``prior="minnesota"``, count all rows of *y*, including the first
             *p* rows used for lags. The minimum depends on the residual variances.

             * ``residual_variances="ar_p"`` (default) requires at least :math:`2p + 2` rows.
             * ``residual_variances="ar_1"`` requires at least :math:`p + 4` rows.
             * Supplying *residual_variances_values* requires at least :math:`p + 2` rows.

             For ``prior="minnesota_fixed"``, see **Fixed error covariance** below.

   :type y: TxM matrix or dataframe

   :param p: Required lag order, supplied as ``p=`` or in *ctl.p*. There is no default.
   :type p: scalar

   :param const: Optional keyword, 1 to include a constant, 0 to omit it. Overrides *ctl.const* for this call. Default = 1. Must be a scalar 0 or 1; the same rule applies to *ctl.const*.
   :type const: scalar

   :param xreg: Optional keyword, exogenous regressors, one row per observation of *y*. Default = none.
   :type xreg: TxK matrix

   :param quiet: Optional keyword, 1 to suppress printing. Default = 0. Must be a scalar 0 or 1; the same rule applies to *ctl.quiet*.
   :type quiet: scalar

   :param ctl: Optional keyword, an instance of a :class:`bvarControl` structure, which holds every setting, including those that have no keyword (such as the intercept prior). When *ctl* is given, its values are used except where a keyword is also given: a keyword given together with *ctl* replaces that field for this call, and *ctl* itself is not changed. *dates* and *freq* are not fields of *ctl* and always apply. A control holds values only: a setting to be chosen is marked in the call with :func:`bvarChoose`. An instance is created by :func:`bvarControlCreate` and has these members:

       .. include:: include/bvarcontrol.rst

   :type ctl: struct

   *ctl* must be a ``bvarControl`` structure or ``{}`` (omitted).
   Other values or structure types are refused.

   :param dates: Optional keyword, POSIX dates for matrix input. Not needed when *y* is a dataframe with a date column. Default = none.
   :type dates: Tx1 vector

   :param freq: Optional keyword, frequency of the dates: ``"annual"``, ``"quarterly"``, ``"monthly"``, ``"weekly"`` or ``"daily"``. Default = inferred from the dates.
   :type freq: string

   :param lag1_prior_mean: Optional keyword, numeric prior mean of each variable's own first-lag coefficient: one value for all variables or one per variable, each in [0,1]. Use 1 for persistent levels and rates, 0 for growth rates. Default = 1. The search holds these means fixed.
   :type lag1_prior_mean: scalar or Mx1 vector

   :param overall_tightness: Optional keyword, how hard the prior pulls: roughly the prior standard deviation of each variable's coefficient on its own first lag. Smaller values pull harder. A number holds it at that value; ``bvarChoose(start)`` chooses it before the fit, by default at the posterior mode (see the Remarks). Default = 0.2.
   :type overall_tightness: scalar or struct

   :param lag_decay: Optional keyword, how much harder longer lags are pulled: the prior standard deviation for lag *l* is the one for lag 1 divided by :math:`l^{\text{lag\_decay}}`. A number, or ``bvarChoose(start)`` to choose it. Default = 1.
   :type lag_decay: scalar or struct

   :param soc_tightness: Optional keyword, tightness of the sum-of-coefficients prior (Doan, Litterman & Sims 1984), which pulls the sum of each variable's own-lag coefficients toward 1. A positive value turns it on, and smaller values pull harder. Its dummy observations use the mean of the first *p* observations. Default = ``{}`` (off). Available with ``prior="minnesota"``, where ``bvarChoose(start)`` can choose it.
   :type soc_tightness: scalar or struct

   :param sur_tightness: Optional keyword, tightness of the single-unit-root prior (Sims 1993), which pulls the system toward a common stochastic trend. Its dummy observation uses the same presample mean. Default = ``{}`` (off). Available with ``prior="minnesota"``, where ``bvarChoose(start)`` can choose it.
   :type sur_tightness: scalar or struct

   :param exogenous_scale: Optional keyword, prior standard deviation of the coefficients on *xreg*, relative to the equation's error standard deviation under ``"minnesota"``. Under ``"minnesota_fixed"``, it multiplies the AR residual standard deviation used to scale the prior, or the square root of a supplied variance. Default = 1.
   :type exogenous_scale: scalar

   :param residual_variances: Optional keyword, ``"ar_p"`` (default) fits each series' AR(p) on the full training sample. Under ``"minnesota_fixed"`` this AR follows *const* and excludes *xreg*. Under ``"minnesota"`` it includes a constant. ``"ar_1"`` drops the first *p* rows, then fits AR(1) with a constant. This keyword clears variance values inherited from the control. Values supplied through *residual_variances_values* in the same call still win. A search mark is available under ``"minnesota"``.
   :type residual_variances: string or struct

   :param residual_variances_values: Optional keyword, a positive vector with one variance per series. These values override the method. ``bvarChoose(v)`` marks the variances for search starting at *v*. Default = empty.
   :type residual_variances_values: Mx1 or 1xM vector, or struct


   :param choose_by: Optional keyword, the objective of a prior search, as in :func:`bvarPriorSelect`: ``"map"`` (default) or ``"ml"``. Used only when a setting is marked with :func:`bvarChoose`.
   :type choose_by: string

   :param prior: Optional keyword. ``"minnesota"`` (default) uses a conjugate prior with a random error covariance. ``"minnesota_fixed"`` uses independent normal coefficient priors and holds the error covariance fixed. Overrides *ctl.prior* and clears settings inherited from *ctl* that apply only to the other prior. Keywords must apply to the selected prior.
   :type prior: string

   :param fixed_covariance: Optional keyword for ``"minnesota_fixed"``. ``"ar_diag"`` (default) uses the residual variances on the diagonal. ``"var_diag"`` uses the diagonal of the OLS VAR residual covariance. ``"var_full"`` uses the full OLS VAR residual covariance.
   :type fixed_covariance: string

   :param cross_tightness: Optional keyword for ``"minnesota_fixed"``. Positive multiplier on the prior standard deviation of other variables' lags, after adjusting for their units. Default = 0.5.
   :type cross_tightness: scalar

   :param sigma_prior_df: Optional keyword for ``"minnesota"``, degrees of freedom of the inverse-Wishart prior on the error covariance. Default = ``{}``, which resolves to M+2. An explicit value must exceed M+1 and be at most 100000.
   :type sigma_prior_df: scalar

   :param n_draws: Optional keyword, number of posterior draws. Default = 5000.
   :type n_draws: scalar

   :param seed: Optional keyword, random number seed, an integer from 0 to 9007199254740991. Default = 42.
   :type seed: scalar

   :param level: Optional keyword, central mass of the coefficient bands *fit.b_bands*: one value, or an ascending vector for several bands, each strictly between 0 and 1. Overrides *ctl.level* for this call. Default = 0.68, the exact 16% and 84% posterior quantiles.
   :type level: scalar or vector

   :param on_error: Optional keyword, ``"stop"`` ends the program when the
                    fit is refused; ``"return"`` returns *fit* with
                    *fit.status* and *fit.status_message* set and prints no
                    refusal message. Overrides *ctl.on_error*. Default =
                    ``"stop"``.
   :type on_error: string

   :return fit: An instance of a :class:`bvarResult` structure containing:

       .. include:: include/bvarresult.rst

       .. list-table::
          :widths: auto

          * - result.prior_search
            - :class:`priorSelectResult` structure, the search run before the fit when a setting was marked with :func:`bvarChoose`; its members are described on the :func:`bvarPriorSelect` page. With nothing marked there is no search: *result.prior_search.ran* is 0 and *result.prior_search.status* is ``"not_run"``.

   :rtype fit: struct

Examples
--------

Four US series
++++++++++++++

::

    new;
    library timeseries;

    // Four quarterly US series, 1960Q1-2019Q4: GDP growth and inflation
    // (annualized percent changes), unemployment and the funds rate (percent)
    data = loadd(getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv"));
    y = selif(
        data,
        data[., "date"] .>= "1960-01-01" .and data[., "date"] .<= "2019-10-01"
    );
    y = y[., "date" "gdp_growth" "inflation" "unemployment" "fed_funds"];

    // Prior center 0 for GDP growth, 1 (random walk) for the three
    // persistent series; overall tightness 0.2
    fit = bvarFit(y, p=2, lag1_prior_mean={ 0, 1, 1, 1 }, overall_tightness=0.2);

The output starts:

::

    BVAR(2), conjugate Minnesota prior
    ================================================================================
    Variables:                         4    Observations:                        240
    Lags:                              2    Effective obs.:                      238
    Constant:                        Yes    Posterior draws:                   5,000
    Tightness:                       0.2    Log marg. lik.:                 -1394.77
    Own-lag mean:            by equation

    Equation 1: gdp_growth (own first-lag prior mean 0)
    Regressor          Center      SD  Lower 68%  Upper 68%
    -------------------------------------------------------
    Constant           1.5249  0.8334     0.6979     2.3519
    gdp_growth(-1)     0.1696  0.0670     0.1030     0.2361
    inflation(-1)     -0.1486  0.0944    -0.2422    -0.0550
    unemployment(-1)  -1.0931  0.6757    -1.7636    -0.4226
    fed_funds(-1)      0.0244  0.1994    -0.1734     0.2223
    gdp_growth(-2)     0.1191  0.0549     0.0646     0.1736
    inflation(-2)     -0.0691  0.0858    -0.1543     0.0160
    unemployment(-2)   1.3124  0.6657     0.6518     1.9729
    fed_funds(-2)     -0.0059  0.1931    -0.1976     0.1858

and continues with the other three equations in the same layout, ending:

::

    Center: analytic matrix-t posterior mean (= median = mode).
    SD and 68% interval: exact (Student-t posterior of each coefficient).

Choosing the lag order by marginal likelihood
++++++++++++++++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    data = loadd(getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv"));
    y = selif(
        data,
        data[., "date"] .>= "1960-01-01" .and data[., "date"] .<= "2019-10-01"
    );
    y = y[., "date" "gdp_growth" "inflation" "unemployment" "fed_funds"];

    // Log marginal likelihood of one to six lags. Marginal likelihoods compare
    // only on the same observations, so each fit starts late enough that all
    // of them explain the same 234 quarters (1961Q3-2019Q4).
    max_lags = 6;
    print "Lags   Log ML";
    for lag (1, max_lags, 1);
        fit = bvarFit(
            y[max_lags-lag+1:rows(y), .],
            p=lag,
            lag1_prior_mean={ 0, 1, 1, 1 },
            quiet=1
        );
        print sprintf("%4d%10.2f", lag, fit.log_ml);
    endfor;

The output is:

::

    Lags   Log ML
       1  -1403.38
       2  -1370.87
       3  -1357.99
       4  -1357.53
       5  -1355.53
       6  -1355.30

A difference in log marginal likelihood is a log Bayes factor: three lags
improve on two by 12.9, after which the gains are small.

Levels data and the sum-of-coefficients prior
++++++++++++++++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    // Seven quarterly US series in levels (logs of GDP, prices, consumption,
    // investment, hours and compensation, and the funds rate), 1959Q1-2008Q4,
    // the data of Giannone, Lenza and Primiceri (2015)
    data = loadd(getGAUSSHome("pkgs/timeseries/examples/data/glp_2015_datasw.csv"));

    // The control struct can hold every setting. Here it turns on the
    // sum-of-coefficients prior, which pulls the lag sums toward a unit root
    struct bvarControl ctl;
    ctl = bvarControlCreate();
    ctl.p = 5;
    ctl.overall_tightness = 0.2;
    ctl.lag1_prior_mean = 1;
    ctl.soc_tightness = 1;
    ctl.quiet = 1;
    with_soc = bvarFit(data, p=ctl.p, ctl=ctl);

    ctl.soc_tightness = {};
    without_soc = bvarFit(data, p=ctl.p, ctl=ctl);

    print "Log ML with the sum-of-coefficients prior:    " sprintf(
        "%.2f",
        with_soc.log_ml
    );
    print "Log ML without it:                            " sprintf(
        "%.2f",
        without_soc.log_ml
    );

The output is:

::

    Log ML with the sum-of-coefficients prior:    3108.22
    Log ML without it:                            3094.62

On these data the prior raises the log marginal likelihood by 13.6. To
choose the prior settings by posterior mode instead, mark them with
:func:`bvarChoose`:
``bvarFit(data, p=5, overall_tightness=bvarChoose(), lag_decay=bvarChoose(), soc_tightness=bvarChoose())``
chooses the overall and sum-of-coefficients tightness and the lag decay,
then fits at the values found.

Remarks
-------

**Model.** With :math:`y_t` the M variables at time *t*,

.. math::

   y_t = c + B_1 y_{t-1} + \cdots + B_p y_{t-p} + \varepsilon_t, \qquad \varepsilon_t \sim N(0, \Sigma).

The Kxm coefficient matrix has equations in columns. Its rows are the
constant (when present), lag 1 for all variables in data-column order,
then lag 2 through lag p in the same order, then the exogenous regressors
in *xreg* column order. No trend is added by :func:`bvarFit`. With a constant
and no exogenous regressors, :math:`B = [c \; B_1 \cdots B_p]'` and K = Mp + 1.
Omitting the constant removes its row; each *xreg* column adds one row.
The conjugate Minnesota prior is

.. math::

   \text{vec}(B) \mid \Sigma \sim N\bigl(\text{vec}(B_0),\; \Sigma \otimes \Omega\bigr), \qquad
   \Sigma \sim IW\bigl((\alpha_0 - M - 1)\,\text{diag}(\sigma_1^2, \ldots, \sigma_M^2),\; \alpha_0\bigr).

:math:`B_0` is zero except each variable's coefficient on its own first lag
(*lag1_prior_mean*). :math:`\Omega` is diagonal: the row for lag *l* of variable *j* is
:math:`\lambda^2 / (l^{2d} \sigma_j^2)`, with :math:`\lambda` the overall tightness and *d* the lag decay, and the
constant's row, the first row when present, is *ctl.const_prior_variance*
(1e7, effectively flat). Both axes of :math:`\Omega` follow this coefficient
row order. The covariance of :math:`\text{vec}(B)` groups all K rows of
equation 1, then equation 2, and so on, on both axes. The residual scales
:math:`\sigma_j^2` come from each variable's own AR(p) regression on the estimation
sample. :math:`\alpha_0` defaults to M + 2.

Because the prior covariance has this Kronecker form, a variable's own lags
and the other variables' lags are shrunk alike, apart from each variable's
scale; this is what keeps the posterior in closed form.

**Posterior.** The posterior is again Normal-inverse-Wishart, so *b_post* is
the exact posterior mean of the coefficients, and the draws are independent
draws from the posterior: there is no burn-in and no convergence to check.
The coefficient standard deviations are exact, and the coefficient bands at
each requested *level* are exact Student-t quantiles. *log_ml* is the natural log marginal likelihood.

**Fixed error covariance.** With ``prior="minnesota_fixed"``, the coefficient
prior is normal with independent entries. The prior standard deviation
for lag *l* of the equation's own variable is *overall_tightness* divided
by *l* raised to *lag_decay*. For another variable's lag, multiply that
standard deviation by *cross_tightness* and by the ratio of the equation's
residual standard deviation to that variable's residual standard deviation.
The constant's variance is *const_prior_variance* times the equation's
residual variance under ``"fixed"``, or the equation's residual variance times
the square of the product *overall_tightness* × *const_tightness* under
``"litterman_coupled"``. The standard deviation of an exogenous coefficient
is the AR residual standard deviation used to scale the prior (or the
square root of a supplied variance) times *exogenous_scale*.

Under ``"ar_diag"``, the residual variances that scale the coefficient prior
also fill the diagonal of the fixed error covariance. The VAR choices use
the sample covariance of the OLS residuals with divisor *T-K*, where *T*
excludes the initial lag rows and *K* includes the constant and exogenous
regressors when present. The separate prior scales still come from
*residual_variances* or *residual_variances_values*. An auxiliary regression
must have full rank and positive residual degrees of freedom. The full
VAR covariance requires at least *M* residual degrees of freedom. The
selected covariance must be positive definite.

The posterior coefficients have an exact joint normal distribution. The
fit returns its mean, median and standard deviations. *b_bands* holds the
exact normal quantiles at each requested *level*, given the fixed covariance.
*log_ml* integrates out the coefficients conditional on the fixed error
covariance. All covariance summaries and all draw blocks contain that
covariance. Each fixed choice uses a covariance estimated from the fitting
sample, unless residual variances are supplied for ``"ar_diag"``. The
conjugate fit integrates out the covariance, so its *log_ml* cannot be
compared with the conditional scores. Comparing scores across fixed
choices also mixes the evidence with how the covariance was estimated.
The independent coefficient draws support :func:`bvarForecast` and
:func:`irfCompute`. Forecasts also simulate future shocks. With a diagonal
fixed covariance (``"ar_diag"`` or ``"var_diag"``), recursive impact
responses across variables are zero and the variable order does not matter.

For a fixed covariance, leave *soc_tightness*, *sur_tightness* and
*sigma_prior_df* empty. Supply numeric prior settings to hold them fixed.
The fit records ``result.prior_search.status="not_run"``.

.. list-table::
   :header-rows: 1
   :widths: auto

   * - Fixed-covariance input or sample
     - Fit behavior
   * - Undefined data or invalid prior settings
     - Refuses the fit and identifies the input that needs attention.
   * - A rank-deficient auxiliary AR or VAR regression
     - Refuses the fit and identifies the auxiliary regression.
   * - Too few residual degrees of freedom
     - Refuses the fit and reports the observation or regressor counts.
   * - A non-positive-definite fixed covariance
     - Refuses the fit and identifies the covariance calculation.

**Choosing the prior center.** Use 1 (a random walk) for series that drift,
such as levels, interest rates and inflation, and 0 for growth rates
(Banbura, Giannone & Reichlin 2010). A random-walk center on a growth rate
pulls toward a persistent series the data do not show; a zero center on a
level pulls toward a series that returns quickly to its mean.

**Choosing the conjugate prior in the same call.** A prior setting given as a plain
number is held at that value. Given as ``bvarChoose(x)``, it is chosen
before the fit, starting at *x* (``bvarChoose()`` starts at the setting's
value in *ctl*, or its default), and the model is then fitted at the values
found. The choice is the posterior mode of the settings, or the maximum of
the marginal likelihood with ``choose_by="ml"``. The settings :func:`bvarPriorSelect` can choose,
and the combinations it offers, apply here too. The result is the fit that
:func:`bvarPriorSelect` with the same keywords followed by
``bvarFit(y, p=ps.fit_settings.p, ctl=ps.fit_settings)`` gives, and *result.prior_search* holds that
search; its printout comes before the fit's unless *quiet* = 1. One
difference: an *overall_tightness* that is left out is held here, at its value
in *ctl* or its default, while :func:`bvarPriorSelect` chooses it; give
:func:`bvarPriorSelect` ``overall_tightness=`` that value to hold it there
too. With nothing
marked there is no search, so ``bvarFit(y, p=ps.fit_settings.p, ctl=ps.fit_settings)`` fits the chosen
prior without searching again.

**Settings in the control struct.** The intercept prior and the other
settings that have no keyword are set in a :class:`bvarControl` structure.
*fit.fit_settings* keeps the settings for reuse. An omitted *sigma_prior_df*
stays empty there, and *fit.sigma_prior_df* holds the value used by the
conjugate fit.

**Refusals and status.** By default a refused fit ends the program with
its message. With ``on_error="return"`` (or *ctl.on_error*) it returns
*fit* with *fit.status* and *fit.status_message* set. A missing or non-finite
value in a modeled series or *xreg* gives status 6. A missing or non-finite
date gives status 7, the code for an invalid date index or other invalid
input or setting. Too few rows give status 1. Linearly dependent regressors
or a singular matrix give status 19. A constant series has zero residual
variance. The fit is refused with a message that
names it (``bvarFit: y column 3 (Y3) is constant (every value is 2). ...``).
A failed search for a setting marked with :func:`bvarChoose` is refused the
same way. A *ctl* that is not a ``bvarControl`` structure, or an *on_error*
that is neither ``"stop"`` nor ``"return"``, always ends the program.
:func:`bvarForecast` refuses a fit whose *status* is not 0.

References
----------

- Banbura, M., D. Giannone, and L. Reichlin (2010). "Large Bayesian vector auto regressions." *Journal of Applied Econometrics*, 25(1), 71-92.
- Doan, T., R. Litterman, and C. Sims (1984). "Forecasting and conditional projection using realistic prior distributions." *Econometric Reviews*, 3(1), 1-100.
- Giannone, D., M. Lenza, and G. E. Primiceri (2015). "Prior selection for vector autoregressions." *Review of Economics and Statistics*, 97(2), 436-451.
- Kadiyala, K. R. and S. Karlsson (1997). "Numerical methods for estimation and inference in Bayesian VAR-models." *Journal of Applied Econometrics*, 12(2), 99-132.
- Litterman, R. B. (1986). "Forecasting with Bayesian vector autoregressions: five years of experience." *Journal of Business & Economic Statistics*, 4(1), 25-38.
- Sims, C. A. (1993). "A nine-variable probabilistic macroeconomic forecasting model." In J. H. Stock and M. W. Watson (eds.), *Business Cycles, Indicators and Forecasting*, University of Chicago Press, 179-212.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`bvarControlCreate`, :func:`bvarChoose`, :func:`bvarForecast`, :func:`bvarPriorSelect`, :func:`varFit`, :func:`varLagSelect`, :func:`forecastEval`

bvarSvFit
=========

Purpose
-------
Fit a Bayesian VAR with stochastic volatility and optional SSVS variable selection.

Format
------

.. function:: result = bvarSvFit(y, p={}, const={}, xreg={}, quiet={}, ctl={}, lag1_prior_mean={}, overall_tightness={}, prior={}, ssvs={}, n_draws={}, n_burn={}, keep_every={}, level={}, seed={})

   :param y: endogenous variables, at least two columns. If a dataframe, column names are used as variable names, and one date column gives the dates of the fit. The order of the columns is the order of the shocks; see Remarks.
   :type y: TxM matrix or dataframe

   :param p: Required lag order, supplied as ``p=`` or in *ctl.p*. There is no default.
   :type p: scalar

   :param const: Optional keyword, 1 to include a constant, 0 to omit it. Overrides *ctl.const* for this call. Default = 1. Must be a scalar 0 or 1; the same rule applies to *ctl.const*.
   :type const: scalar

   :param xreg: Optional keyword, exogenous regressors, one row per row of *y*. Overrides *ctl.xreg*. :func:`bvarSvForecast` then needs their future values.
   :type xreg: TxK matrix

   :param quiet: Optional keyword, set to 1 to suppress printed output. Overrides *ctl.quiet*. Must be a scalar 0 or 1; the same rule applies to *ctl.quiet*.
   :type quiet: scalar

   :param ctl: Optional keyword, an instance of a :class:`bvarSvControl` structure. An instance is initialized by calling :func:`bvarSvControlCreate` and the following members can be set:

       .. include:: include/bvarsvcontrol.rst

   :type ctl: struct

   *ctl* must be a ``bvarSvControl`` structure or ``{}`` (omitted).
   Other values or structure types are refused.

   :param lag1_prior_mean: Optional keyword, prior mean of each variable's coefficient on its own first lag: one value for every variable or one per variable, each in [0,1]. Default = 1; overrides the control. With SSVS on, every value must be 1.
   :type lag1_prior_mean: scalar or vector

   :param overall_tightness: Optional keyword, Minnesota prior tightness. Smaller values pull the coefficients harder toward their prior means. Default = 0.2; overrides the control.
   :type overall_tightness: scalar

   :param prior: Optional keyword, coefficient prior. ``"minnesota"`` is the only choice in this release and the default; ``"flat"`` and ``"horseshoe"`` stop with a message. Overrides *ctl.prior*.
   :type prior: string

   :param ssvs: Optional keyword, 1 to turn on variable selection, 0 to turn it off. Default = 0; overrides the control.
   :type ssvs: scalar

   :param n_draws: Optional keyword, number of sampler sweeps after burn-in. Default = 20000; overrides the control.
   :type n_draws: scalar

   :param n_burn: Optional keyword, number of burn-in sweeps, which are discarded. Default: equal to *n_draws* when no control is given, otherwise *ctl.n_burn* (20000 in a new control). Overrides the control.
   :type n_burn: scalar

   :param keep_every: Optional keyword, keep one draw out of every *keep_every* sweeps after burn-in. The fit keeps floor(*n_draws* / *keep_every*) draws, 2,000 at the defaults. Must not exceed *n_draws*. Default = 10; overrides the control.
   :type keep_every: scalar

   :param level: Optional keyword, central masses of the credible bands, each strictly between 0 and 1, in ascending order. Default = 0.68; overrides the control. The printed intervals use the first level.
   :type level: scalar or vector

   :param seed: Optional keyword, random seed, an integer from 0 to 2^53-1. Default = 42; overrides the control.
   :type seed: scalar

   :return result: An instance of a :class:`bvarSvResult` structure containing:

       .. include:: include/bvarsvresult.rst

   :rtype result: struct

Examples
--------

A default fit and its volatility paths
++++++++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    // Use 1960Q1-2019Q4 from the shipped vintage.
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));

    // Growth is centered at 0; persistent inflation and the funds rate at 1.
    fit = bvarSvFit(data, p=2, lag1_prior_mean={ 0, 1, 1 });

    // Posterior median of each shock's standard deviation, one row per date
    // in fit.fit_dates. Average it over 1975-1984 and 1985-2006.
    dates = asDate(fit.fit_dates);
    early = between(dates, "1975", "1985", "left");
    later = between(dates, "1985", "2007", "left");
    sd_early = meanc(selif(fit.shock_sd_median, early));
    sd_later = meanc(selif(fit.shock_sd_median, later));

    print "Shock SD, 1975-1984 and 1985-2006:";
    print sprintf("%-12s %8.3f %8.3f", fit.var_names, sd_early, sd_later);

The printout:

::

    BVAR-SV(2), minnesota prior on the coefficients
    ================================================================================
    Variables:                         3    Observations:                        240
    Lags:                              2    Effective obs.:                      238
    Constant:                        Yes    Sweeps after burn-in:                20,000
    SSVS:                            Off    Burn-in sweeps:                   20,000
    Keep every:                       10    Kept draws:                        2,000

    Stochastic volatility parameters by shock (posterior medians; shocks ordered first variable first)
    Shock           mu    phi  sigma2  phi acceptance
    -------------------------------------------------
    gdp_growth   1.797  0.935   0.112           0.844
    inflation    0.695  0.882   0.227           0.904
    fed_funds   -2.216  0.929   0.656           0.852

    Equation 1: gdp_growth
    Regressor        Median      SD  Lower 68%  Upper 68%
    -----------------------------------------------------
    Constant         2.1085  0.3422     1.7970     2.4543
    gdp_growth(-1)   0.2259  0.0634     0.1638     0.2871
    inflation(-1)   -0.1062  0.0775    -0.1814    -0.0311
    fed_funds(-1)    0.0153  0.1455    -0.1269     0.1649
    gdp_growth(-2)   0.1590  0.0550     0.1037     0.2135
    inflation(-2)   -0.0521  0.0591    -0.1103     0.0062
    fed_funds(-2)    0.0300  0.1344    -0.1084     0.1641

    Equation 2: inflation
    Regressor        Median      SD  Lower 68%  Upper 68%
    -----------------------------------------------------
    Constant         0.2641  0.2395     0.0207     0.4918
    gdp_growth(-1)   0.0431  0.0288     0.0148     0.0700
    inflation(-1)    0.6061  0.0658     0.5416     0.6741
    fed_funds(-1)    0.2416  0.0912     0.1497     0.3323
    gdp_growth(-2)  -0.0096  0.0227    -0.0310     0.0135
    inflation(-2)    0.1150  0.0569     0.0596     0.1717
    fed_funds(-2)   -0.1254  0.0850    -0.2146    -0.0431

    Equation 3: fed_funds
    Regressor        Median      SD  Lower 68%  Upper 68%
    -----------------------------------------------------
    Constant        -0.0799  0.0315    -0.1118    -0.0505
    gdp_growth(-1)   0.0179  0.0062     0.0122     0.0246
    inflation(-1)    0.0133  0.0077     0.0069     0.0216
    fed_funds(-1)    1.3340  0.0519     1.2822     1.3871
    gdp_growth(-2)   0.0113  0.0047     0.0072     0.0160
    inflation(-2)    0.0002  0.0061    -0.0056     0.0060
    fed_funds(-2)   -0.3470  0.0513    -0.3991    -0.2947

    Center: posterior median of 2,000 kept draws.
    SD: over all 20,000 sweeps after burn-in. 68% interval: equal-tailed quantiles of the kept draws.

    Shock SD, 1975-1984 and 1985-2006:

    gdp_growth      3.924    1.944
    inflation       2.157    1.312
    fed_funds       1.189    0.321

Save a fit and use it in another session
++++++++++++++++++++++++++++++++++++++++

The kept draws are part of the result, so a fit loaded from a file gives the
same forecasts, responses and diagnostics as the original:

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));
    fit = bvarSvFit(data, p=2, lag1_prior_mean={ 0, 1, 1 }, quiet=1);

    ret = saveStruct(fit, "sv_fit");

    // In a later session
    struct bvarSvResult old_fit;
    { old_fit, ret } = loadStruct("sv_fit", "bvarSvResult");
    fc = bvarSvForecast(old_fit, 4, quiet=1);
    print fc.median;

Output:

::

           3.2061841        2.2738067        1.4909945
           2.9632235        2.2935226        1.4482936
           2.9298068        2.1420061        1.4691811
           2.9709326        2.1828208        1.4878153

Compare several seeds
+++++++++++++++++++++

Each fit is one chain. Fits with different seeds show how much the sampler's
randomness moves the estimates:

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    // Use 1960Q1-2019Q4 from the shipped vintage.
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));

    // The four fits differ only in the seed.
    for chain (1, 4, 1);
        fit = bvarSvFit(
            data,
            p=2,
            lag1_prior_mean={ 0, 1, 1 },
            seed=41 + chain,
            quiet=1
        );
        dx = mcmcDiagnostics(fit, quiet=1);
        print sprintf(
            "Seed %d: funds rate on its first lag %.4f, smallest bulk ESS %.0f",
            fit.seed,
            fit.b_median[4, 3],
            dx.min_bulk_ess
        );
    endfor;

Output:

::

    Seed 42: funds rate on its first lag 1.3340, smallest bulk ESS 799
    Seed 43: funds rate on its first lag 1.3343, smallest bulk ESS 676
    Seed 44: funds rate on its first lag 1.3337, smallest bulk ESS 776
    Seed 45: funds rate on its first lag 1.3321, smallest bulk ESS 667

Variable selection
++++++++++++++++++

Stochastic search variable selection (SSVS) reports, for each lag coefficient,
the posterior probability that it belongs in the model:

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    // Use 1960Q1-2019Q4 from the shipped vintage.
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));

    // SSVS needs the default lag1_prior_mean of 1.
    fit = bvarSvFit(data, p=2, ssvs=1, quiet=1);

    // Rows: constant, then lags 1 and 2 of growth, inflation and the funds
    // rate. One column per equation.
    print "Inclusion probabilities of the coefficients:";
    print fit.pip_b;
    print "Inclusion probabilities of L[2,1], L[3,1] and L[3,2]:";
    print fit.pip_u;

Output:

::

    Inclusion probabilities of the coefficients:

           1.0000000        1.0000000        1.0000000
          0.85850000      0.029500000      0.010500000
         0.032500000        1.0000000     0.0015000000
        0.0010000000       0.77400000        1.0000000
          0.76400000      0.026000000     0.0030000000
         0.027500000       0.55100000     0.0025000000
        0.0020000000       0.55350000        1.0000000
    Inclusion probabilities of L[2,1], L[3,1] and L[3,2]:

         0.073000000
        0.0055000000
        0.0045000000

A larger system
+++++++++++++++

Twenty quarterly series:

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/fred_qd_large.csv");
    data = loadd(
        fname,
        "gdp + cons + inv + defl + cpi + pce_core + payroll + unemp + hours + wage + indpro + caputil + housing + m2 + ffr + gs10 + tbill + sp500 + spread + exrate"
    );

    // Growth series are centered at 0. Unemployment, capacity utilization,
    // interest-rate levels and the yield spread are centered at 1.
    prior_means = { 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 1, 1, 1, 0, 1, 0 };

    // More shrinkage for the larger system.
    fit = bvarSvFit(
        data,
        p=2,
        lag1_prior_mean=prior_means,
        overall_tightness=0.1,
        quiet=1
    );

    // Persistence of each shock's log variance
    print sprintf("%-10s %6.3f", fit.var_names, fit.sv_phi_median);

Output:

::

    gdp         0.888
    cons        0.947
    inv         0.811
    defl        0.962
    cpi         0.808
    pce_core    0.874
    payroll     0.893
    unemp       0.584
    hours       0.518
    wage        0.920
    indpro      0.635
    caputil     0.845
    housing     0.881
    m2          0.619
    ffr         0.944
    gs10        0.738
    tbill       0.907
    sp500       0.652
    spread      0.595
    exrate      0.830

Exogenous regressors
++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds + unemployment");
    // Use 1960Q1-2019Q4 from the shipped vintage.
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));

    y = data[., "date" "gdp_growth" "inflation" "fed_funds"];
    x = data[., "unemployment"];

    // Growth is centered at 0; persistent inflation and the funds rate at 1.
    fit = bvarSvFit(y, p=2, xreg=x, lag1_prior_mean={ 0, 1, 1 }, quiet=1);

    // The exogenous regressor is the last row of each coefficient matrix.
    print fit.b_median[rows(fit.b_median), .];
    print fit.b_bands[1].lower[rows(fit.b_median), .];
    print fit.b_bands[1].upper[rows(fit.b_median), .];

Output:

::

         0.048752618     -0.026258725     -0.022175102
        -0.050915780     -0.086225076     -0.032291061
          0.15159317      0.032826521     -0.013260755

Remarks
-------

**Model.** The VAR has constant coefficients and residuals :math:`e_t` whose
covariance matrix changes over time:

.. math::

   y_t = c + B_1 y_{t-1} + \cdots + B_p y_{t-p} + C x_t + e_t, \qquad
   L e_t = \varepsilon_t, \qquad
   \varepsilon_{i,t} \sim N(0, \exp(h_{i,t}))

:math:`L` is lower triangular with ones on its diagonal and does not change
over time. The shocks :math:`\varepsilon_{i,t}` are uncorrelated with each
other. The log variance of each shock follows its own AR(1) process:

.. math::

   h_{i,t} = \mu_i + \phi_i (h_{i,t-1} - \mu_i) + \sigma_i \eta_{i,t}, \quad \eta_{i,t} \sim N(0, 1)

**Order of the shocks.** The shocks follow the columns of *y*, first variable
first. Shock 1 is the residual of variable 1. Shock *i* is what remains of
variable *i*'s residual after the residuals of variables 1 to *i* - 1 are
taken into account, so within the period shock *i* moves variable *i* and
the variables after it, but not those before it. Element *i* of
*fit.sv_mu_median*, *fit.sv_phi_median* and *fit.sv_sigma2_median* belongs to
shock *i*. The order of the columns can change the estimates and the
forecasts.

*fit.alpha_draws* holds the entries below the diagonal of :math:`-L`, row by
row: [2,1], [3,1], [3,2], and so on. With these signs, variable *i*'s
residual is the sum of :math:`\alpha_{i,j}` times the residual of each earlier
variable *j*, plus shock *i*.

**Sweeps and kept draws.** By default the sampler runs 20,000 burn-in sweeps,
which are discarded, and 20,000 more. One sweep in every 10 is kept, 2,000
draws in all.

- Posterior means and standard deviations use every sweep after burn-in:
  *b_mean*, *b_sd*, the *_mean* and *_sd* fields of the volatility parameters,
  *shock_sd_mean* and *resid_sd_mean*. So do the acceptance rates in
  *phi_accept_rate*.
- Medians, bands, inclusion probabilities, *unstable_draw_fraction* and every
  *_draws* field use the kept draws. So do :func:`bvarSvForecast`,
  :func:`irfCompute` and :func:`mcmcDiagnostics`.

The printed tables show medians, standard deviations and the interval at the
first *level*.

**Memory.** The kept draws are stored in the result. The two date-path fields,
*shock_sd_draws* and *resid_sd_draws*, take most of the space: each holds
*n_kept* x (T - p) x m numbers of 8 bytes. With four series, 240 quarters and
four lags, the default fit holds about 32 MB, of which these two fields take
30 MB. A fit that would need more than 4 GB for them stops with a message
before sampling; raise *keep_every* or lower *n_draws*.

**Fitted values and residuals** are computed at the posterior mean *b_mean*.

**Dates.** When *y* has a date column, *fit.dates* holds all T dates and
*fit.fit_dates* the dates of the fitted rows, p + 1 to T. The rows of
*fitted*, *residuals* and the *shock_sd* and *resid_sd* summaries match
*fit_dates*. Both fields are empty when *y* has no date column.

**Explosive draws.** The coefficients are not restricted to be stable.
*unstable_draw_fraction* is the share of kept draws whose VAR has a root on or
outside the unit circle. These draws are kept.

**Coefficient prior.** The Minnesota prior treats the coefficients as
independent normals. Each variable's own first lag has mean *lag1_prior_mean*;
every other coefficient has mean 0. With :math:`v_i` the residual variance of
variable *i* from *ctl.residual_variances*, the prior standard deviation at
lag *l* is

- overall_tightness / :math:`l^{\text{lag\_decay}}` for a variable's own lags,
- that value times cross_tightness times :math:`\sqrt{v_i / v_j}` for the lags
  of variable *j* in the equation of variable *i*.

The constant has prior variance *ctl.const_prior_variance* times :math:`v_i`
by default, and each exogenous regressor *ctl.exogenous_scale* squared times
:math:`v_i`.

**Priors of the volatility parameters and the loadings.** The prior for
:math:`\mu_i` is :math:`N(0, 100^2)`. The prior for :math:`(\phi_i + 1)/2` is
:math:`\operatorname{Beta}(5, 1.5)`, so :math:`\phi_i` lies between -1 and 1
and has prior mean of about 0.54. The prior for :math:`\sigma_i^2` is
:math:`\operatorname{Gamma}(1/2, \text{rate } 1/2)`, the distribution of the
square of a standard normal variable. The log variance just before the first
fitted observation has the stationary distribution
:math:`N(\mu_i, \sigma_i^2 / (1 - \phi_i^2))`. Without SSVS, each entry of
:math:`L` below the diagonal has a :math:`N(0, 10^2)` prior. No setting changes
these priors.

**Sampler.** Each :math:`\phi_i` is drawn with a Metropolis-Hastings step whose
acceptance rate is in *phi_accept_rate*. :func:`mcmcDiagnostics` counts a
warning when a rate is below 0.20. By default the volatility step interweaves
two parameterizations of the log variances (Kastner and Fruhwirth-Schnatter
2014), which is intended to improve mixing. Set ``ctl.use_asis = 0`` to turn
this off.

**SSVS variable selection.** With ``ssvs=1``, each lag coefficient
:math:`b_j` gets a spike-and-slab prior (George and McCulloch 1993) in place
of the Minnesota prior:

.. math::

   b_j \mid \gamma_j \sim (1-\gamma_j) \cdot N(0, \tau_{0,j}^2) + \gamma_j \cdot N(0, \tau_{1,j}^2),
   \qquad P(\gamma_j = 1) = \pi_b

The spike has the smaller standard deviation, :math:`\tau_{0,j} = c_0 \, se_j`,
and the slab the larger, :math:`\tau_{1,j} = c_1 \, se_j`, where :math:`se_j`
is the coefficient's least-squares standard error (George, Sun and Ni 2008).
The defaults are :math:`c_0` = *ctl.ssvs_c0* = 0.01, :math:`c_1` =
*ctl.ssvs_c1* = 100 and :math:`\pi_b` = *ctl.ssvs_pi_b* = 0.5. A standard error
below :math:`10^{-8}` times the largest one is raised to that value.

Both components are centered at 0, also for own first lags. The widths do not
depend on *overall_tightness*, *cross_tightness* or *lag_decay*. Positive
*ctl.soc_tightness* or *ctl.sur_tightness* still add their dummy observations.

The constant and any exogenous regressors always stay in the model: each
coefficient has a :math:`N(0, 100^2)` prior, whatever the Minnesota settings,
and a reported inclusion probability of 1.

Each entry of :math:`L` below the diagonal gets a spike-and-slab prior too,
with standard deviations *ctl.ssvs_u_tau0* = 0.001 and *ctl.ssvs_u_tau1* = 1
and slab probability *ctl.ssvs_pi_u* = 0.5.

*fit.pip_b* is, for each lag coefficient, the share of kept draws in which it
was in the slab. *fit.pip_u* is the same share for the entries of :math:`L`
below the diagonal, row by row, in the order of *alpha_draws*.

**Convergence.** When the smallest measured bulk or tail effective sample size
(ESS) is at or below 400, the fit prints the parameter it belongs to and about
how many sweeps after burn-in (*n_draws*) would reach 400 at the same
*keep_every*. With ``quiet=1`` it prints neither; call
:func:`mcmcDiagnostics` instead. In these messages ``B[i,j]`` is row *i* of
the coefficient matrix in equation *j*, ``alpha[i,j]`` is minus the entry
[*i*, *j*] of :math:`L`, as in *alpha_draws*, and ``mu[i]``, ``phi[i]`` and
``sigma2[i]`` belong to shock *i*. Call :func:`mcmcDiagnostics` for the R-hat
and ESS of every fit you report. It describes one fit; fits with different
seeds are not pooled.

When a kept draw or a posterior mean or standard deviation is not finite, the
fit stops with a message.

**Settings.** *fit.fit_settings* holds the settings the fit used, in a
:class:`bvarSvControl` structure. Pass it as *ctl* to repeat the fit:
``bvarSvFit(y, ctl=fit.fit_settings)``. The structure includes *xreg*, which
must have as many rows as *y*: to refit on other rows, also pass their
regressors with ``xreg=``. With other data, the same call computes
the residual variances of the prior again from those data, unless you supplied
*residual_variances_values* yourself. The variances a fit used are in
*fit.residual_variances_values*.

References
----------

- George, E.I. and R.E. McCulloch (1993). "Variable selection via Gibbs sampling." *Journal of the American Statistical Association*, 88(423), 881-889.
- George, E.I., D. Sun and S. Ni (2008). "Bayesian stochastic search for VAR model restrictions." *Journal of Econometrics*, 142(1), 553-580.
- Kastner, G. and S. Fruhwirth-Schnatter (2014). "Ancillarity-sufficiency interweaving strategy (ASIS) for boosting MCMC estimation of stochastic volatility models." *Computational Statistics & Data Analysis*, 76, 408-423.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`bvarSvControlCreate`, :func:`bvarSvForecast`, :func:`irfCompute`, :func:`mcmcDiagnostics`, :func:`bvarFit`, :func:`tvpSvFit`

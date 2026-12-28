tvpSvFit
========

Purpose
-------
Fit a time-varying-parameter VAR with stochastic volatility.

Format
------

.. function:: result = tvpSvFit(y, p={}, quiet={}, ctl={}, n_draws={}, n_burn={}, seed={}, level={}, stable={})

   :param y: Data with one or more model variables. A single date column is excluded from the model.
   :type y: matrix or dataframe

   :param p: Required positive integer lag order. Pass ``p=``; this is not a field of the control.
   :type p: scalar

   :param quiet: Optional keyword, scalar 0 to print or 1 to suppress printing. Default = 0. Overrides *ctl.quiet*, which must also be 0 or 1.
   :type quiet: scalar

   :param ctl: Optional keyword, a ``tvpSvControl`` from ``tvpSvControlCreate()`` or ``{}`` (omitted). Other values or structure types are refused. The control supplies settings such as *const* (0 or 1, default 1), *keep_every* and prior scales. It has no lag-order field.
   :type ctl: struct

   :param n_draws: Optional keyword, number of post-burn sweeps. Default = 20000; overrides *ctl.n_draws*. Every *keep_every*-th sweep (default 10) is kept.
   :type n_draws: scalar

   :param n_burn: Optional keyword, burn-in sweeps. Default = 20000; overrides *ctl.n_burn*.
   :type n_burn: scalar

   :param seed: Optional keyword, random seed. Default = 42; overrides the control.
   :type seed: scalar

   :param level: Optional keyword, ascending central masses strictly between 0 and 1 of the *_bands* outputs. The band for level L runs from the 100(1-L)/2 to the 100(1+L)/2 percentile of the kept draws (probabilities (1-L)/2 and (1+L)/2). Default = 0.68; overrides *ctl.level*. ``{}`` and ``""`` mean not given, so with *ctl* the control's *level* is kept. Levels whose probabilities, rounded to 15 digits, collide or reach 1 stop with a message.
   :type level: scalar or vector

   :param stable: Optional keyword, 0 to keep every coefficient path or 1 to restrict the coefficients to paths that are stable at every fit date (Cogley and Sargent 2005). Default = 0; overrides *ctl.stable*. See Remarks.
   :type stable: scalar

   :return result: A ``tvpSvResult``. *b_mean*, *alpha_mean*, *shock_sd_mean* and *resid_sd_mean* hold posterior means of the coefficients, the contemporaneous relations, the structural shock standard deviations and the reduced-form residual standard deviations, one row per fit date (after a date column when *y* is dated). *b_mean* and *b_sd* list each equation's constant first (when present), then the variables for each lag, in columns named like ``inflation_constant``. *b_median*, *alpha_median*, *shock_sd_median* and *resid_sd_median* hold the posterior medians with the same rows and columns, and *b_bands*, *alpha_bands*, *shock_sd_bands* and *resid_sd_bands* are arrays of :class:`band` structures, one per *level*, whose *lower* and *upper* have that layout too. *w_median* and *w_bands* summarize the diagonal of the log-variance drift covariance W, one column per variable. *b_draws*, *alpha_draws*, *shock_sd_draws* and *resid_sd_draws* hold the kept draws, one row per kept draw and fit date. *level* and *dates* (the dates of the rows of *y*, empty when *y* is undated) are returned. The result also stores the last *p* observations and the fit settings, so :func:`tvpSvForecast`, :func:`irfCompute` and the diagnostics also work on a fit saved and reloaded in a later session.
   :rtype result: struct

Examples
--------

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    result = tvpSvFit(data, p=2);

    // Structural shock SDs at the last fit date: median and 68% band
    t = result.n_obs;
    print result.shock_sd_median[t, .];
    print result.shock_sd_bands[1].lower[t, .];
    print result.shock_sd_bands[1].upper[t, .];

    // Responses at the last fit date, and forecasts
    irf = irfCompute(result, 20);
    fc = tvpSvForecast(result, 8);
    print fc.median;

Remarks
-------

The result's *fit_settings* field is a ``tvpSvControl`` with the settings
used for the fit, including keyword overrides. An automatic *training_sample*
stays empty in *fit_settings* so it can be resolved again when refitting.
:func:`forecastEval` uses these settings to run a full chain at every start
date and makes a forecast. Chain time depends on *n_burn* + *n_draws*.
Each forecast simulates ``floor(n_draws / keep_every)`` paths, one per kept draw, before any are dropped.

The default ``prior="fixed"`` sets the drift scales to 0.01 for the
intercepts (*k_q_const*), 0.01 for the lag coefficients (*k_q_lags*), 0.10
for the contemporaneous relationships (*k_s*) and 0.02 for the log
variances (*k_w*). Each has a keyword and a control field of the same
name.

For series in levels, consider smaller coefficient drift scales,
especially when large lagged values can turn a small coefficient change
into a large change in the fitted series. Set *k_q_const* and *k_q_lags* by
keyword or in the control returned by :func:`tvpSvControlCreate`.

**Which draws each output uses.** Means, standard deviations, *q_mean*,
*s_mean*, *kappa_acceptance*, *unstable_draw_fraction* and
*volatility_acceptance* use every sweep after the burn-in. Every
median and band, :func:`irfCompute`, :func:`tvpSvForecast` and the stored
draws use the kept draws (every *keep_every*-th sweep). The exception is
*kappa_summary*, whose medians and percentiles use every sweep after the
burn-in.

**Bands.** The default 68% band runs from the 16th to the 84th percentile
of the kept draws at each date; it is pointwise. Percentiles further out,
such as the 5th and 95th of a 90% band (``level=0.68|0.90``), rest on fewer
draws beyond them, so they need more effective draws than the 16th and 84th
for the same precision. The structural and reduced-form standard deviations
have no posterior standard deviation field, because their posterior variance
is infinite after the first fit date. W has no posterior mean for a different
reason: the prior on each diagonal element of W is inverse gamma with shape
1, which has no mean, and the data do not remove that tail, so the result
gives its median and bands instead.

**Explosive coefficient paths.** By default (*stable* = 0, a keyword and a
control field) every coefficient path is kept, as in Primiceri (2005).
*unstable_draw_fraction* is then the share of draws after burn-in whose
coefficient path has a companion root of modulus 1 or more at some fit
date, and above 50% the fit warns that most draws are explosive. With
*stable* = 1 the sampler rejects such a path and keeps the previous one,
which restricts the coefficients to paths that are stable at every fit date
(Cogley and Sargent 2005). *unstable_draw_fraction* is then the share of
proposed paths rejected after burn-in, and above 50% the fit warns that the
posterior may press against the stability boundary. The two shares measure
different things, so values from the two settings are not comparable.
:func:`tvpSvForecast` redraws explosive future coefficient paths only for a
fit with *stable* = 1 (Cogley, Morozov and Sargent 2005).

**Exact zeros without a constant.** With *const* = 0 the fit stops when, at a
fit date, the first variable and all lags of every variable are exactly zero.
For one series this is *p* + 1 zeros in a row, which can happen in a series
such as policy rate changes. The model then fits that date perfectly, so its
volatility cannot be estimated. Use *const* = 1 (the default), or set
the keywords *exact_volatility_correction* = 0 and a *volatility_offset* small
next to the squared data: 0.001 suits data in percent and is too large for
growth rates in decimals.

**Printed report.** The report shows the reduced-form residual standard
deviations at the first, middle and last fit dates, and the coefficients at
the last fit date with their first band. The result holds every date and every
requested band. "Vol. path accept." is *volatility_acceptance*, the share of
proposed volatility paths accepted. "Explosive paths" (*stable* = 0) or
"Rejected paths" (*stable* = 1) is *unstable_draw_fraction*.

With ``prior="estimated"`` the fit warns, even with *quiet* = 1, when the
smallest effective sample size is 400 or less, or when any effective sample
size cannot be computed, as happens when a coefficient path never changes.

**Drift scales.** The scales for the intercepts, the lag coefficients and the
contemporaneous relations multiply standard errors from the training sample;
the scale for the log variances is in log-variance units. All are per period.
The *implied_drift* column of *kappa_summary* is the median scale times the
square root of the number of fit dates minus one, the drift it implies over the
whole fit sample. For the fixed prior, the prior mean of the coefficient drift
covariance Q is the scaled training covariance times tau / (tau - k - 1), with
tau the training observations and k the number of coefficients in all equations.

**kappa_acceptance** gives the Metropolis acceptance rates of the scale
steps used by ``prior="estimated"``. Under the default fixed prior no scale
is sampled and every rate is missing.

**data_ratio** compares the median over dates of the posterior mean shock
standard deviation with the shock standard deviation of a
constant-coefficient VAR on the fit sample: the diagonal of the Cholesky
factor of the OLS residual cross-product divided by T, the number of fit
dates.

The forecast bands from :func:`tvpSvForecast` come from simulated paths
that include future shocks, future parameter drift and parameter
uncertainty. A fit saved and reloaded in a later session can be forecast.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`irfCompute`, :func:`tvpSvForecast`, :func:`bvarSvFit`

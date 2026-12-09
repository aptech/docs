tvpSvFit
========

Purpose
-------
Fit a time-varying-parameter VAR with stochastic volatility.

Format
------

.. function:: result = tvpSvFit(y, p={}, quiet={}, ctl={}, n_draws={}, n_burn={}, seed={}, quantile_levels={}, irf_shock_size={}, stable={})

   :param y: Data with at least two model variables. A single date column is excluded from the model.
   :type y: matrix or dataframe

   :param p: Required positive integer lag order. Pass ``p=``; this is not a field of the control.
   :type p: scalar

   :param quiet: Optional keyword, scalar 0 to print or 1 to suppress printing. Default = 0. Overrides *ctl.quiet*, which must also be 0 or 1.
   :type quiet: scalar

   :param ctl: Optional keyword, a ``tvpSvControl`` from ``tvpSvControlCreate()`` or ``{}`` (omitted). Other values or structure types are refused. The control supplies settings such as *const* (0 or 1, default 1), *xreg*, thinning and prior scales. It has no lag-order field.
   :type ctl: struct

   :param n_draws: Optional keyword, number of post-burn sweeps. Default = 20000; overrides *ctl.n_draws*. Every *keep_every*-th sweep (default 10) is kept.
   :type n_draws: scalar

   :param n_burn: Optional keyword, burn-in sweeps. Default = 20000; overrides *ctl.n_burn*.
   :type n_burn: scalar

   :param seed: Optional keyword, random seed. Default = 42; overrides the control.
   :type seed: scalar

   :param quantile_levels: Optional keyword, increasing percentile levels strictly between 0 and 1 for every percentile output and for *irf*. Default = ``0.16|0.5|0.84``; overrides *ctl.quantile_levels*.
   :type quantile_levels: vector

   :param irf_shock_size: Optional keyword, the shock size for the fit-time responses requested with *ctl.irf_dates*: ``"date"``, ``"average"`` or ``"unit"``, as *shock_size* in :func:`tvpSvIrf`. Default = ``"date"``; overrides *ctl.irf_shock_size*.
   :type irf_shock_size: string

   :param stable: Optional keyword, 0 to keep every coefficient path or 1 to restrict the coefficients to paths that are stable at every fit date (Cogley and Sargent 2005). Default = 0; overrides *ctl.stable*. See Remarks.
   :type stable: scalar

   :return result: A ``tvpSvResult``. *b_mean*, *alpha_mean*, *sigma_mean* and *resid_sd_mean* hold posterior means of the coefficients, the contemporaneous relations, the structural shock standard deviations and the reduced-form residual standard deviations, one row per fit date (after a date column when *y* is dated). *b_mean* and *b_sd* list each equation's constant first (when present), then the variables for each lag, in columns named like ``inflation_constant``. *b_quantiles*, *alpha_quantiles*, *sigma_quantiles* and *resid_sd_quantiles* hold their percentiles at *quantile_levels*, with each element's levels side by side in columns named like ``inflation_q16``. *w_quantiles* holds percentiles of the diagonal of the log-variance drift covariance W. *quantile_levels* is returned. The result also stores the kept draws, the last *p* observations and the fit settings, so :func:`tvpSvForecast`, :func:`tvpSvIrf` and the diagnostics also work on a fit saved and reloaded in a later session.
   :rtype result: struct

Examples
--------

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    result = tvpSvFit(data, p=2);
    fc = tvpSvForecast(result, 8);
    print fc.median;

Remarks
-------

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
percentile output, *irf*, :func:`tvpSvIrf`, :func:`tvpSvForecast` and the
stored draws use the kept draws (every *keep_every*-th sweep).

**Percentiles.** The default 16th and 84th percentiles bound a 68%
pointwise credible band at each date. Percentiles further out, such as the
5th and 95th of a 90% band, rest on fewer draws beyond them, so they need
more effective draws than the 16th and 84th for the same precision. The
structural and reduced-form standard deviations have no posterior standard
deviation field, because their posterior variance is infinite after the
first fit date. W has no posterior mean for a different reason: the prior on
each diagonal element of W is inverse gamma with shape 1, which has no mean,
and the data do not remove that tail, so the result gives its percentiles
instead.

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

.. seealso:: Functions :func:`tvpSvIrf`, :func:`tvpSvForecast`, :func:`bvarSvFit`

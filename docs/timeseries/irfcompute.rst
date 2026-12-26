irfCompute
==========

Purpose
-------
Compute impulse responses from a VAR, VECM, BVAR, SV-BVAR or TVP-VAR-SV fit,
with Cholesky, generalized, sign-restricted or long-run identification.

Format
------

.. function:: irf = irfCompute(fit, h={}, var_names={}, quiet=0, identification="", shock_size={}, restrictions={}, level={0.68, 0.90}, n_draws={}, max_tries={}, seed=42, cumulative=0, ctl={}, fit_date={}, compare_to={}, n_boot={})

   :param fit: result from :func:`varFit`, :func:`vecmFit` (or :func:`vecmAuto`), :func:`bvarFit`, :func:`bvarSvFit` or :func:`tvpSvFit`.
   :type fit: struct

   :param h: positive integer last horizon. Responses are returned for horizons 0 (impact) to *h*.
   :type h: scalar

   :param var_names: Optional keyword, variable names for the output. Default = the names stored in *fit*.
   :type var_names: Mx1 string array

   :param quiet: Optional keyword, set to 1 to suppress printed output. Default = 0.
   :type quiet: scalar

   :param identification: Optional keyword, how the structural shocks are identified.

       .. list-table::
           :widths: auto

           * - "cholesky"
             - Recursive ordering of the variables (default).
           * - "generalized"
             - Generalized responses, which do not depend on the ordering.
           * - "sign"
             - Sign and zero restrictions given with *restrictions*. Implied when *restrictions* is given.
           * - "long_run"
             - Long-run restrictions: shock *j* has no long-run effect on variables 1 to *j*-1.

       Supported combinations:

       .. list-table::
           :widths: auto
           :header-rows: 1

           * - Fit
             - Identifications
           * - :func:`varFit`
             - cholesky, generalized, long_run
           * - :func:`vecmFit`
             - cholesky, generalized
           * - :func:`bvarFit`
             - cholesky, sign, long_run
           * - :func:`bvarSvFit`
             - cholesky, sign
           * - :func:`tvpSvFit`
             - cholesky

   :type identification: string

   :param shock_size: Optional keyword, the size of each shock: a string, read ignoring case, or a number. Default = ``"one_sd"``.

       .. list-table::
           :widths: auto

           * - "one_sd"
             - One standard deviation (default). For :func:`bvarSvFit` results, one standard deviation at the last sample period; for :func:`tvpSvFit` results, at *fit_date*.
           * - "unit_own_impact"
             - Each shock moves its own variable by exactly 1 on impact.
           * - a number *x*
             - Each shock moves its own variable by *x* on impact, for example ``0.25`` for a quarter-point rise in an interest rate, or ``-0.25`` for a fall. The responses are *x* times those of ``"unit_own_impact"``.
           * - "average"
             - :func:`tvpSvFit` results only: the contemporaneous relations at *fit_date*, with each shock's standard deviation set to that draw's geometric mean over all fit dates (exp of the average of h/2). The shock has the same size at every date.

       ``"unit_own_impact"`` and a number need Cholesky identification, and apply to results of every fit. For posterior and bootstrap bands, ``"unit_own_impact"`` divides each draw's responses by that draw's own impacts before the median and the bands are taken; a number *x* then multiplies the median and the band edges by *x*, which is the same as multiplying each draw, up to rounding. With a negative *x* each band's lower edge comes from the upper edge of the ``"unit_own_impact"`` band, and the reverse. *irf.shock_size* is then ``"unit_own_impact"`` and *irf.shock_scale* holds *x*. Generalized, sign-restricted and long-run responses are to one-standard-deviation shocks; another *shock_size* stops with a message, as do an empty string, 0, a missing, infinite or complex value, more than one number, a number so large that the responses overflow, and any unit-shock request whose responses are not finite (for example an explosive model at a long horizon).
   :type shock_size: string or scalar

   :param restrictions: Optional keyword, sign and zero restrictions from :func:`signRestrictions`, or the restriction table itself.
   :type restrictions: struct or Nx4 string array

   :param level: Optional keyword, central masses of the pointwise bands: credible bands for posterior fits, bootstrap confidence bands for :func:`varFit` results. Default = ``{ 0.68, 0.90 }``; ``{}`` and ``""`` give the default. Sign-restricted and long-run responses from :func:`bvarFit` results support only 0.68 and 0.90. Masses that are not in ascending order are refused. :func:`tvpSvFit` results take any central masses except those whose probabilities (1-L)/2 and (1+L)/2, rounded to 15 digits, collide or reach 1.

       Impulse responses show 68% and 90% bands; classical forecasts show 95%; use ``level=`` for any other.
       :func:`bvarSvFit` results accept any ascending masses strictly between 0 and 1, with Cholesky and sign identification.
       :func:`tvpSvFit` results accept any ascending masses strictly between 0 and 1, except those whose rounded probabilities collide or reach 1.

   :type level: scalar or vector

   :param n_draws: Optional keyword, :func:`bvarFit` results only: number of posterior draws to use, the first *n_draws* stored, at most *fit.n_kept*. Default = all stored draws. For :func:`bvarSvFit` and :func:`tvpSvFit` results, which use all kept draws, *n_draws* stops with a message.
   :type n_draws: scalar

   :param max_tries: Optional keyword, sign identification: what happens when a rotation fails the restrictions. Not given (the default), each failed rotation is followed by a new posterior draw; see Remarks. A positive integer instead tries up to *max_tries* rotations on the same posterior draw before the draw is dropped. Default = {}.
   :type max_tries: scalar

   :param seed: Optional keyword, random seed for sign identification and for the bootstrap of :func:`varFit` results. Default = 42.
   :type seed: scalar

   :param cumulative: Optional keyword, set to 1 to also return cumulative responses (running sums over the horizons) in *irf.cirf*; *irf.irf* still holds the responses. The printed tables then show the cumulative responses, and the printout says so; :func:`bandTable` gives them too, and :func:`plotIrf` draws them by default (``plot_type="irf"`` draws the responses); for results with bands, the bands that go with them are in *irf.cirf_bands*. For fits with posterior draws, *irf.cirf* is the median of each draw's running sums, not the running sum of the medians in *irf.irf*. Default = 0. Not available for :func:`tvpSvFit` results.
   :type cumulative: scalar

   :param n_boot: Optional keyword, :func:`varFit` results: number of bootstrap replicates for the bands. Default = 2000 for Cholesky responses of a VAR with a constant and no trend or *xreg*; ``0`` returns point responses only. Other :func:`varFit` results (no constant, a trend, *xreg*, generalized or long-run identification) get point responses and a printed note; *n_boot* above 0 for them stops with a message. See Remarks.
   :type n_boot: scalar

   :param ctl: Optional keyword, an instance of an :class:`svarControl` structure (:func:`svarControlCreate`) with the rotation sampler and the prior for zero restrictions. Narrative restrictions are not available in this release: leave *ctl.narrative_restr* empty. Not available for :func:`vecmFit` or :func:`tvpSvFit` results.
   :type ctl: struct

   *ctl* must be a ``svarControl`` structure or ``{}`` (omitted).
   Other values or structure types are refused.

   :param fit_date: Optional keyword, :func:`tvpSvFit` results only: the fit date whose coefficients, contemporaneous relations and shock standard deviations give the responses, as stored in *fit.fit_dates* or as a ``"YYYY-MM-DD"`` string for a dated fit. Default = the last fit date. An empty string, or a string array holding one, stops with a message.
   :type fit_date: scalar or string

   :param compare_to: Optional keyword, :func:`tvpSvFit` results only: a second fit date. For each kept draw the response at *compare_to* is subtracted from the response at *fit_date*, and *irf.irf* and *irf.bands* summarize those differences. An empty string, or a string array holding one, stops with a message.
   :type compare_to: scalar or string

   :return irf: An instance of an :class:`irfResult` structure containing:

       .. include:: include/irfresult.rst

   :rtype irf: struct

Examples
--------

Cholesky responses from a VAR, with bootstrap bands
+++++++++++++++++++++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    y = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    y = selif(y, between(y[., "date"], "1960", "2020", "left"));

    // The ordering GDP, inflation, funds rate lets the funds rate react to
    // output and prices within the quarter.
    fit = varFit(y, p=4, quiet=1);

    irf = irfCompute(fit, 12);

    // Response of GDP growth to a funds rate shock, with the 90% band
    h = 0:12;
    gdp_row = 3 * h + 1;
    print h ~ irf.bands[2].lower[gdp_row, 3] ~ irf.irf[gdp_row, 3]
            ~ irf.bands[2].upper[gdp_row, 3];

    // Normalize each own-variable impact to 1
    irf_unit = irfCompute(fit, 12, shock_size="unit_own_impact");

    // A funds rate shock that raises the rate by 0.25 on impact:
    // the response of GDP growth
    irf_25 = irfCompute(fit, 12, shock_size=0.25, quiet=1);
    print h ~ irf_25.irf[gdp_row, 3];

The printout starts with the model, the number of bootstrap replicates, the
shock description and the bands, followed by one table per shock. Row *h*
of the table for a shock holds the least-squares responses of every
variable *h* quarters after the shock. The bands are in *irf.bands*:
68% first, then 90%.

Posterior bands from a BVAR
+++++++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    y = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    // Use 1960Q1-2019Q4 from the shipped vintage.
    y = selif(y, between(y[., "date"], "1960", "2020", "left"));

    // Growth is centered at 0; persistent inflation and the funds rate at 1.
    fit = bvarFit(y, p=4, lag1_prior_mean={ 0, 1, 1 }, quiet=1);

    irf = irfCompute(fit, 12, quiet=1);

    // Response of GDP growth to a funds rate shock, with the 68% band
    tbl = bandTable(irf, "gdp_growth", shock="fed_funds");
    print tbl[., "horizon" "lower_68" "median" "upper_68"];

Each posterior draw gives one set of responses; *irf.irf* is the pointwise
median and *irf.bands* holds the pointwise quantiles across draws.

A monetary policy shock identified with sign restrictions
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    y = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    // Use 1960Q1-2019Q4 from the shipped vintage.
    y = selif(y, between(y[., "date"], "1960", "2020", "left"));

    // Growth is centered at 0; persistent inflation and the funds rate at 1.
    fit = bvarFit(y, p=4, lag1_prior_mean={ 0, 1, 1 }, quiet=1);

    // A contractionary monetary shock raises the funds rate and lowers
    // inflation for the first four quarters (Uhlig 2005).
    signs = signRestrictions(
        { "fed_funds"     "monetary" "0:4" "+",
                               "inflation" "monetary" "0:4" "-" }
    );

    irf = irfCompute(fit, 20, restrictions=signs);

    plotIrf(irf);

The printout lists the restrictions as resolved against the fit, the number
of accepted draws and of attempts, and the responses to the *monetary*
shock. Shocks without
restrictions are not identified and are left out of the printout and the
plot.

Responses from a BVAR with stochastic volatility
++++++++++++++++++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    y = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    // Use 1960Q1-2019Q4 from the shipped vintage.
    y = selif(y, between(y[., "date"], "1960", "2020", "left"));

    // Growth is centered at 0; persistent inflation and the funds rate at 1.
    fit = bvarSvFit(y, p=2, lag1_prior_mean={ 0, 1, 1 }, quiet=1);

    // Recursive shocks, one standard deviation in 2019Q4, with 50% and 80%
    // bands and running sums of the responses
    irf = irfCompute(fit, 8, level={ 0.5, 0.8 }, cumulative=1, quiet=1);

    print "Draws with a root on or outside the unit circle:" irf.n_unstable_draws;

    // Cumulative response of GDP growth to a funds rate shock
    tbl = bandTable(irf, "gdp_growth", shock="fed_funds");
    print tbl;

Output:

::

    Draws with a root on or outside the unit circle:       267.00000

             horizon           median         lower_50         upper_50         lower_80         upper_80
           0.0000000        0.0000000        0.0000000        0.0000000        0.0000000        0.0000000
           1.0000000     0.0060857455     -0.029244966      0.044658291     -0.061557766      0.082858548
           2.0000000      0.016133738     -0.041151658      0.084728136      -0.10321788       0.15456118
           3.0000000      0.025846903     -0.055401892       0.11906963      -0.14523865       0.21918588
           4.0000000      0.031949026     -0.072054641       0.15207189      -0.18065722       0.28258913
           5.0000000      0.034984327     -0.095443668       0.18277615      -0.22000973       0.33768591
           6.0000000      0.034584884      -0.12225670       0.21050621      -0.27192712       0.39418945
           7.0000000      0.031510392      -0.15052761       0.23186019      -0.32481194       0.45512694
           8.0000000      0.025298084      -0.18652194       0.25265640      -0.39337577       0.50160046

Responses at two dates from a TVP-VAR
+++++++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/primiceri_rebuild.csv");
    y = loadd(fname, "date + inflation + unemployment + tbill_3m");
    tfit = tvpSvFit(y, p=2, quiet=1);

    // Responses at the last fit date, then in 1975Q1
    irf = irfCompute(tfit, 20);
    irf75 = irfCompute(tfit, 20, fit_date="1975-01-01", quiet=1);

    // 1995Q1 minus 1975Q1, draw by draw, with each shock at that draw's
    // average size so the difference reflects transmission
    dif = irfCompute(tfit, 20, fit_date="1995-01-01", compare_to="1975-01-01",
        shock_size="average", quiet=1);
    plotIrf(dif);

A band of *dif* that excludes zero says the response changed between the two
dates. Two separate bands that overlap do not show that it did not.

Long-run identification
+++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/blanchard_quah_1989.csv");
    y = loadd(fname, "gnp_growth + unemployment");

    fit = varFit(y, p=8, quiet=1);

    // Shock 2 has no long-run effect on the level of output
    irf = irfCompute(fit, 40, identification="long_run", quiet=1);

    // Block 0 of the responses is the structural impact matrix
    print irf.irf[1:2, .];

Responses of the levels from a VECM
+++++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    // Canadian employment, productivity, real wage and unemployment, 1980Q1-2000Q4
    fname = getGAUSSHome("pkgs/timeseries/examples/data/canada.csv");
    y = loadd(fname);

    struct vecmResult vr;
    vr = vecmFit(y, 1, p=2, det_case=3, quiet=1);

    struct irfResult ir;
    ir = irfCompute(vr, 8);

The first block of the printout:

::

    Impulse responses: Cholesky (recursive) identification
    ================================================================================
    Model             VECM, rank 1
    Shock size        one standard deviation
    Horizons          0 to 8

    Responses to e shock (point estimates)
    h              e       prod         rw          U
    -------------------------------------------------
    0         0.3743     0.0020    -0.0726    -0.2000
    1         0.6302     0.0282    -0.1691    -0.3758
    2         0.7987     0.0467    -0.1676    -0.4712
    3         0.9058     0.0228    -0.0876    -0.5209
    4         0.9623    -0.0243     0.0390    -0.5358
    5         0.9797    -0.0858     0.1956    -0.5238
    6         0.9679    -0.1557     0.3681    -0.4929
    7         0.9354    -0.2291     0.5456    -0.4494
    8         0.8890    -0.3023     0.7198    -0.3984

The response of unemployment (U) to an employment shock two quarters later:

::

    h = 2;
    print ir.irf[h*4 + 4, 1];       // -0.4712

Remarks
-------

The literal default ``level={0.68, 0.90}`` has no effect on point-only
results. Other band requests require a posterior or band-enabled route.
The requested masses must be ascending; the headline band uses ``level[1]``.

**Bootstrap bands for VAR results.** For Cholesky responses of a
:func:`varFit` result the bands are bias-corrected bootstrap confidence
bands (Kilian 1998), computed as in Kilian and Lutkepohl (2017, chapter 12):

1. The least-squares slope coefficients are corrected for their
   small-sample bias with the closed-form approximation of Pope (1990).
   While the corrected VAR has a root on or outside the unit circle, the
   correction is scaled back in steps of 1%; at 1% the last correction is
   kept, and a printed line says so. A least-squares VAR with such a root
   is left uncorrected, and a printed line says so. These lines are also
   kept in *irf.bands_message*.
2. Each replicate starts from *p* consecutive observations at a random
   point of the sample, is simulated forward from the corrected
   coefficients and resampled residuals, and is refitted by least squares
   with the same lag order, constant and *resid_cov*. Its slope
   coefficients are bias-corrected the same way and its responses computed
   with its own residual covariance. A replicate whose least-squares VAR
   has a root on or outside the unit circle is left uncorrected;
   *irf.n_unstable_draws* counts these. If a replicate's correction scaled
   back to 1% still leaves such a root, the last correction is kept and a
   printed line, also kept in *irf.bands_message*, gives their number.
3. The bands are pointwise percentiles (Type 7) of the replicate responses
   at each horizon, and of their running sums for *irf.cirf_bands*. The
   original code takes its percentiles by another rule, so its band edges
   can differ slightly from these on the same replicates.

The same replicates also give bands for the forecast error variance shares,
which :func:`fevdCompute` returns from responses to one-standard-deviation
shocks.

*irf.irf* remains the least-squares point response, so a band need not be
centered on it. Data with a constant are demeaned before the bootstrap,
which leaves the estimates unchanged and makes the bands independent of
the level of the data. *irf.n_draws* holds the number of replicates. Each
replicate refits the VAR, so a large model takes longer: a three-variable
VAR(24) on 419 monthly observations with 2,000 replicates takes about
3 seconds on a computer using 16 threads, and about 30 seconds on one
thread.
Use ``n_boot=0`` when only the point responses are needed.

If the estimate or a replicate cannot be fitted or bias-corrected (for
example, regressors that are collinear to working precision, or lags so
nearly collinear that the bias correction cannot be computed to working
precision), the default
call returns the point responses without bands; with *n_boot* given, it
stops with a message. Either way *irf.bands_message* (or the message) says
which fit failed. *irf.bands_message* is ``""`` when the bands are complete
with nothing to report.

Bootstrap bands for VAR results without a constant or with a trend or
*xreg*, and for generalized or long-run responses, are not computed in this
release.

**VAR covariance.** Cholesky and generalized responses use *fit.sigma*,
the covariance chosen by :func:`varFit`'s *resid_cov*. Long-run responses
follow the same divisor when refitting. A change from ``"ml"`` to ``"df"``
multiplies one-standard-deviation responses by
:math:`\sqrt{(T-p)/(T-p-K)}` for the same model. Unit-own-impact responses
and forecast error variance shares are unchanged by this scalar choice.

**Accepted VAR results.** A :func:`vecmToVar` result is refused; pass the
:func:`vecmFit` result itself. A *varResult* built by hand must supply *sigma* for
Cholesky or generalized responses, together with its companion matrix and
model dimensions; *sigma_ml* alone is insufficient.

**VECM results.** The fitted VECM is written as a VAR in levels, and the
responses are the moving-average matrices of that VAR multiplied by the
impact matrix of the shocks. They are responses of the levels of the series,
not of their differences; in a cointegrated system they need not die out,
because a shock can move the levels permanently. Cholesky responses use the
Cholesky factor of *vr.sigma_u*, so they depend on the order of the columns
of *y*. Generalized responses move the other residuals as they are
correlated with the shocked one (Pesaran and Shin 1998); they do not depend
on the order, and the response to the first shock equals the Cholesky one.
The responses are point estimates without bands, so a *level* other than
the default, *n_draws*, *n_boot*, *restrictions* and *ctl* stop with a
message, and *seed* and *max_tries* are not used. *irf.fit_type* is
``"VECM, rank r"`` with the fitted rank. ``cumulative=1`` puts the sums of
the responses from horizon 0 to *h* in *irf.cirf*. The
responses are already responses of the levels, so use it only when the
running sum has a meaning for your series, for example when a series is a
growth rate and you want the response of its level.

**Layout of the responses.** *irf.irf* has (*h* + 1) · *m* rows and
*m* columns. Rows *h* · *m* + 1 to (*h* + 1) · *m* hold horizon *h*;
element [*i*, *j*] of that block is the response of variable *i* to shock
*j*. The first block is the impact matrix. The bands, the cumulative
responses and the point responses use the same layout.

**Cholesky identification** orthogonalizes the innovations with the lower
Cholesky factor of their covariance matrix, so variable 1 can affect all
others within the period and variable *m* affects none of the others
within the period. Reorder the data columns to change the ordering.

**Generalized responses** (Pesaran and Shin 1998) shock one innovation at a
time and integrate out the others using their historical correlation. They
do not depend on the ordering, but the shocks are not orthogonal.

**Sign restrictions** (Uhlig 2005; Rubio-Ramirez, Waggoner and Zha 2010).
Each attempt takes one of the stored posterior draws of the coefficients
and covariance matrix at random and one random orthogonal rotation of its
Cholesky factor. If the rotation fails a restriction, the next attempt takes
a new posterior draw. Attempts continue until as many draws are accepted as
were considered (*n_draws*), so a stored draw can be used more than once,
each time with a different rotation. Each posterior draw then counts in
proportion to the share of its rotations that satisfy the restrictions,
the posterior of Uhlig (2005) and of the sign-only sampler of Arias,
Rubio-Ramirez and Waggoner (2018).
*irf.n_draws_attempted* counts the attempts and *irf.n_draws_accepted* the
accepted draws. The call stops with an error if 10,000 attempts for each
requested draw do not give that many accepted draws. With zero restrictions
alone every rotation is admissible, and each stored draw is used once. Zero restrictions
are imposed exactly by building the rotation one column at a time (Arias,
Rubio-Ramirez and Waggoner 2018). They are available for :func:`bvarFit`
results only. Sign identification needs posterior draws, so it is
not available for :func:`varFit` results.

**Weights for zero restrictions.** By default, the weights on accepted
draws correspond to a prior on the impulse responses. The distribution
does not depend on the order of the shocks or the units of the data
after converting the responses back. Simulation results can differ
across runs, especially when a few draws have large weights. The same weighting applies when a zero is imposed
beyond the lag length.

Set *ctl.zero_weights* to ``"structural"`` for a prior on the structural
coefficients, as in the figures of Arias, Rubio-Ramirez and Waggoner (2018).
With this setting, rescaling a variable can change the results even after
conversion. For recursive identification, use ``identification="cholesky"``.

*irf.zero_weights* records the prior. Responses, running sums and variance
shares use the same weights. With zero restrictions, :func:`irfCompute`
prints a warning when *irf.weight_ess* is below 400 unless you set
``quiet=1``. If *irf.weight_ess* is small compared with
the number of accepted draws, a few draws can have a large effect on
medians and bands. Fit the model with more draws and check the estimates
with a second seed.

With *max_tries* given, the sampler tries up to *max_tries* rotations
on the same posterior draw. If none meets the restrictions the draw
counts only in *irf.n_draws_attempted*. With ``max_tries=1`` the target
distribution is the same as the default, but you may need to fit the
model with more draws. For example, if about 2% of the rotations pass,
``n_draws=50000`` in :func:`bvarFit` gives about 1,000 accepted draws.
A :func:`bvarSvFit` result stores *n_draws* / *keep_every* draws, so raise
*n_draws* by that factor too.

With zeros, a correction for repeated attempts keeps the target
distribution the same for every value of *max_tries*. With signs alone
and a large *max_tries*, nearly every draw that can satisfy the restrictions
is kept and counts equally. This changes the posterior and can noticeably
change the bands when the restrictions are tight.

**Long-run restrictions** (Blanchard and Quah 1989) make the long-run
impact matrix lower triangular: shock *j* has no permanent effect on the
level of variables 1 to *j*-1 when those variables enter in differences.
A VAR fit must be stable (*fit.is_stationary* = 1). The function refits the
original data with its constant, data-row trend and user *xreg* before
identifying the long-run responses. For a hand-built result this route
therefore needs the original data and deterministic settings.

**Posterior summaries are pointwise.** Responses are computed draw by draw
and then summarized horizon by horizon; the band at one horizon is not a
joint statement about the whole path.

**SV-BVAR fits.** The responses of a :func:`bvarSvFit` result use the shock
variances of the last sample period, held fixed over the horizon. With Cholesky
identification the impact matrix of each kept draw is
:math:`L^{-1} \operatorname{diag}(\exp(h_T / 2))`, recursive in the column order
of the fitted data, first variable first. Sign restrictions rotate the Cholesky
factor of the same covariance matrix. *irf.irf* is the pointwise median over the
draws; *irf.irf_point* is empty, and so is *irf.fevd_point*. :func:`fevdCompute`
gives the variance shares. With ``shock_size="unit_own_impact"`` or a number,
the impact matrix of each draw is :math:`L^{-1}` (times the number), which does
not depend on the variances of the last sample period.

With Cholesky identification every kept draw is used, also one whose VAR has a
root on or outside the unit circle; *irf.n_unstable_draws* counts those. If the
responses of a draw become infinite within the horizon, the call stops with a
message, with either identification. It also stops when the responses would need
more than 4 GB; use a smaller *h* or a fit with fewer kept draws. With sign restrictions *irf.n_unstable_draws* is 0, which does not mean
that there are no such draws; see *fit.unstable_draw_fraction*.

``"generalized"`` and ``"long_run"`` identification, zero restrictions,
*n_draws*, and ``shock_size="unit_own_impact"`` or a number with sign
restrictions stop with a message.

**TVP-VAR-SV fits.** Each kept draw of a :func:`tvpSvFit` result holds its
coefficients, contemporaneous relations and shock standard deviations at
*fit_date* fixed over the horizon, with recursive identification in the
column order of the fitted data. *irf.irf* is the pointwise median over the
kept draws and *irf.bands* the pointwise bands; *irf.fit_date*,
*irf.compare_to* and *irf.shock_size* record the request. With the default
``shock_size="one_sd"``, responses at two dates differ partly because the
shocks differ in size; ``"average"`` or ``"unit_own_impact"`` keep the shock
size the same, so a difference reflects the transmission. Bands at tail
levels such as 0.90 need more effective draws than the 68% band for the same
precision. On a :func:`tvpSvFit` result, an identification other than
Cholesky, *restrictions*, *cumulative* = 1, *n_draws*, *ctl* and *n_boot*
stop with a message; *seed* and *max_tries* are not
used.

References
----------

- Arias, J.E., J.F. Rubio-Ramirez and D.F. Waggoner (2018). "Inference based on structural vector autoregressions identified with sign and zero restrictions: theory and applications." *Econometrica*, 86(2), 685-720.
- Kilian, L. (1998). "Small-sample confidence intervals for impulse response functions." *Review of Economics and Statistics*, 80(2), 218-230.
- Kilian, L. and H. Lutkepohl (2017). *Structural Vector Autoregressive Analysis*. Cambridge University Press. Chapter 12.
- Blanchard, O.J. and D. Quah (1989). "The dynamic effects of aggregate demand and supply disturbances." *American Economic Review*, 79(4), 655-673.
- Lutkepohl, H. (2005). *New Introduction to Multiple Time Series Analysis*. Springer. Chapters 2.3 and 9.
- Pesaran, M.H. and Y. Shin (1998). "Generalized impulse response analysis in linear multivariate models." *Economics Letters*, 58(1), 17-29.
- Pope, A.L. (1990). "Biases of estimators in multivariate non-Gaussian autoregressions." *Journal of Time Series Analysis*, 11(3), 249-258.
- Rubio-Ramirez, J.F., D.F. Waggoner and T. Zha (2010). "Structural vector autoregressions: theory of identification and algorithms for inference." *Review of Economic Studies*, 77(2), 665-696.
- Uhlig, H. (2005). "What are the effects of monetary policy on output? Results from an agnostic identification procedure." *Journal of Monetary Economics*, 52(2), 381-419.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`signRestrictions`, :func:`vecmFit`, :func:`tvpSvFit`, :func:`fevdCompute`, :func:`hdCompute`, :func:`plotIrf`, :func:`bandTable`, :func:`svarControlCreate`

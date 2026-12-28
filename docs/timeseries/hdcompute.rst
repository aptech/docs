hdCompute
=========

Purpose
-------
Decompose the observed series of a VAR or BVAR fit into the contributions of
the structural shocks and of the path with no shocks.

Format
------

.. function:: hd = hdCompute(fit, quiet=0, identification="", bands=0, level={0.68, 0.90}, n_draws={})

   :param fit: result from :func:`varFit` or :func:`bvarFit`.
   :type fit: struct

   :param quiet: Optional keyword, set to 1 to suppress printed output. Default = 0.
   :type quiet: scalar

   :param identification: Optional keyword, ``"cholesky"`` (the only option at present).
   :type identification: string

   :param bands: Optional keyword, :func:`bvarFit` results: set to 1 to add pointwise posterior bands for each shock's contribution. Default = 0.
   :type bands: scalar

   :param level: Optional keyword, central masses of the bands. Default = ``{ 0.68, 0.90 }``.

       Bayesian results show 68% and 90% bands; classical forecasts show 95%; use ``level=`` for any other.
       hdCompute adds posterior bands only when ``bands=1``.

   :type level: scalar or vector

   :param n_draws: Optional keyword, number of posterior draws used for the bands, the first *n_draws* stored, at most *fit.n_kept*. Default = all stored draws.
   :type n_draws: scalar

   :return hd: An instance of an :class:`hdResult` structure containing:

       .. include:: include/hdresult.rst

   :rtype hd: struct

Examples
--------

Which shocks moved GDP growth?
++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    y = selif(data, between(data[., "date"], "1960", "2020", "left"));

    fit = varFit(y, p=4, quiet=1);
    hd = hdCompute(fit);
    plotHd(hd);

The first of the three tables:

::

    gdp_growth: last 8 of 236 quarters
                              Effect of the shock to
    Period  Actual  Baseline  gdp_growth  inflation  fed_funds
    ----------------------------------------------------------
    2018Q1    3.24      3.06        0.39      -0.02      -0.19
    2018Q2    2.12      3.06       -1.07       0.00       0.13
    2018Q3    2.49      3.06       -0.56      -0.09       0.08
    2018Q4    0.57      3.06       -2.36      -0.01      -0.12
    2019Q1    2.49      3.06       -0.53       0.06      -0.10
    2019Q2    3.33      3.06        0.41       0.28      -0.42
    2019Q3    4.65      3.06        1.71       0.51      -0.62
    2019Q4    2.72      3.06       -0.60       0.38      -0.11

Work with the stored effects
++++++++++++++++++++++++++++

Continuing the example above:

::

    // The first usable row includes its contemporaneous shock
    print hd.shocks[1, .];

    // Contribution of the funds rate shock (shock 3) to GDP growth (column 1)
    t = hd.n_obs;
    ffr_to_gdp = hd.hd[2 * t + 1:3 * t, 1];

The contributions add up to the data
++++++++++++++++++++++++++++++++++++

::

    gdp = hd.initial[., 1];
    for j (1, hd.m, 1);
        gdp = gdp + hd.hd[(j - 1) * t + 1:j * t, 1];
    endfor;

    // Equals the data after the first p observations
    print maxc(abs(gdp - y[fit.p + 1:rows(y), "gdp_growth"]));

Posterior bands from a BVAR
+++++++++++++++++++++++++++

::

    bfit = bvarFit(y, p=4, quiet=1);
    hd = hdCompute(bfit, bands=1, n_draws=1000);

Remarks
-------

The literal default ``level={0.68, 0.90}`` has no effect on point-only
results. Other band requests require a posterior or band-enabled route.
The requested masses must be ascending; the headline band uses ``level[1]``.

**Reading the printout.** There is one table per variable, for the last eight
periods. In each row the actual value equals the baseline plus the effects of
the shocks. An effect in a period includes every shock of that kind since the
start of the sample, not only the shock of that period. Rows add up except for
rounding. With more than seven shocks, each table shows the five with the
largest effects in its rows, and *Others* is the sum of the rest. Effects in
*Others* can offset each other.

**Baseline and first shock.** The baseline, *hd.initial*, is the path without
the shocks since the start of the sample: the initial p observed lag values
plus the constant, data-row trend and *xreg* terms carried forward through the
fitted VAR. Shocks before the sample are part of the baseline, so in the first
periods the effects are small. The first usable
innovation, at data row p + 1, is included in its shock contributions and
in every later observation it affects. VAR fits with *xreg* are supported.

**VAR covariance.** Structural shocks use *fit.sigma*, following
*resid_cov*. Switching from ``"ml"`` to ``"df"`` divides these standardized
shocks by :math:`\sqrt{(T-p)/(T-p-K)}`. The corresponding impact matrix
increases by that factor, so the contributions and the initial path do
not change. A hand-built *varResult* must supply *sigma* and the data,
coefficients and deterministic settings. A :func:`vecmToVar` result is
refused.

**Decomposition.** Each observation is the sum of the contributions of the
structural shocks up to that date plus the contribution of the initial
lag values and deterministic terms:

.. math::

   y_t = \sum_{j=1}^{m} \sum_{s=p+1}^{t} \Theta_{t-s}[\cdot, j]\, \varepsilon_{j,s} + y_t^{\text{init}}

where :math:`\Theta_h` are the Cholesky responses and
:math:`\varepsilon_t = P^{-1} u_t` the structural shocks, with
:math:`\Sigma = P P'`. The parts add up to the data by construction;
*hd.max_abs_gap*, the largest difference, only measures rounding.

**Order of the variables.** The shocks are recursive, in the order of the
variables: a shock can move the variables after it in the same period, and the
variables before it one period later. Another order gives other shocks.

**Layout.** *hd.hd* stacks the shocks: rows (*j* - 1) · *n_obs* + 1 to
*j* · *n_obs* hold the contribution of shock *j*, one column per variable.

**BVAR fits.** The decomposition is evaluated at the posterior mean of the
coefficients and covariance matrix, so it adds up exactly. With
``bands=1``, *hd.hd_median* and *hd.hd_bands* summarize the contributions
draw by draw; these summaries do not add up to the data, only each draw's
contributions do.

References
----------

- Kilian, L. and H. Lutkepohl (2017). *Structural Vector Autoregressive Analysis*. Cambridge University Press. Section 4.3.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`plotHd`, :func:`irfCompute`, :func:`fevdCompute`, :func:`varFit`, :func:`bvarFit`

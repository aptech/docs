fevdCompute
===========

Purpose
-------
Compute the forecast error variance decomposition from impulse responses.

Format
------

.. function:: fevd = fevdCompute(irf, quiet=0)

   :param irf: an instance of an :class:`irfResult` structure from :func:`irfCompute`.
   :type irf: struct

   :param quiet: Optional keyword, set to 1 to suppress printed output. Default = 0.
   :type quiet: scalar

   :return fevd: An instance of a :class:`fevdResult` structure containing:

       .. include:: include/fevdresult.rst

   :rtype fevd: struct

Examples
--------

From a VAR, with bootstrap bands
++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    y = selif(data, between(data[., "date"], "1960", "2020", "left"));

    fit = varFit(y, p=4, quiet=1);

    // Responses with 68% and 90% bootstrap bands (2,000 replicates)
    irf = irfCompute(fit, 12, quiet=1);

    // Variance shares, with bands from the same replicates
    fevd = fevdCompute(irf);

    // Share of GDP growth's 8-quarter forecast error variance due to each
    // shock, then the 90% band
    print fevd.fevd[7 * 3 + 1, .];
    print fevd.bands[2].lower[7 * 3 + 1, .];
    print fevd.bands[2].upper[7 * 3 + 1, .];

    // An ML fit gives the same variance shares
    fit_ml = varFit(y, p=4, resid_cov="ml", quiet=1);
    irf_ml = irfCompute(fit_ml, 12, n_boot=0, quiet=1);
    fevd_ml = fevdCompute(irf_ml, quiet=1);

With posterior bands
++++++++++++++++++++

::

    bfit = bvarFit(y, p=4, quiet=1);

    signs = signRestrictions(
        { "fed_funds" "monetary" "0:4" "+",
          "inflation" "monetary" "0:4" "-" }
    );
    birf = irfCompute(bfit, 20, restrictions=signs, quiet=1);

    bfevd = fevdCompute(birf);

    // 68% band for the monetary shock's share of GDP growth at 8 quarters
    tbl = bandTable(bfevd, "gdp_growth", shock="monetary");
    print tbl[8, "lower_68" "median" "upper_68"];

From a BVAR with stochastic volatility
++++++++++++++++++++++++++++++++++++++

Continuing the example above:

::

    svfit = bvarSvFit(y, p=2, lag1_prior_mean={ 0, 1, 1 }, quiet=1);
    sirf = irfCompute(svfit, 8, quiet=1);

    // Shares at the shock variances of 2019Q4, the last sample period
    sfevd = fevdCompute(sirf);

The printout for the funds rate:

::

    Variable fed_funds (posterior median)
    h      gdp_growth   inflation   fed_funds
    -----------------------------------------
    1          0.0021      0.0006      0.9966
    2          0.0067      0.0022      0.9893
    3          0.0133      0.0038      0.9798
    4          0.0193      0.0049      0.9710
    5          0.0243      0.0057      0.9639
    6          0.0283      0.0063      0.9584
    7          0.0312      0.0068      0.9539
    8          0.0336      0.0071      0.9505

Remarks
-------

**VAR covariance choice.** For the same fitted model, changing
:func:`varFit`'s *resid_cov* scales every one-standard-deviation response
by the same factor. It cancels from the variance shares, so FEVD is
unchanged. Generalized responses are refused because this function
requires orthogonal shocks. Recompute with Cholesky or long-run
identification. A :func:`vecmToVar` result cannot be passed through
:func:`irfCompute`; pass the :func:`vecmFit` result itself.

**Definition.** The share of variable *i*'s *h*-step forecast error
variance due to shock *j* is

.. math::

   \text{FEVD}_{i,j}(h) = \frac{\sum_{\ell=0}^{h-1} \Theta_\ell[i,j]^2}{\sum_{\ell=0}^{h-1} \sum_{k=1}^{m} \Theta_\ell[i,k]^2}

where :math:`\Theta_\ell` is the response matrix at horizon :math:`\ell`.
Each row of shares sums to 1.

**Layout.** *fevd.fevd* has *h* · *m* rows: rows *b* · *m* + 1 to
(*b* + 1) · *m* hold the (*b* + 1)-step shares, so the first block is the
one-step decomposition.

**Bootstrap bands for VAR results.** When :func:`irfCompute` adds
bootstrap bands to the Cholesky responses of a :func:`varFit` result (see
its Remarks), the same replicates give bands for the variance shares: each
replicate's shares are computed with the formula above from that
replicate's responses, and *fevd.bands* holds their pointwise percentiles
(Type 7) at the central masses in *fevd.level*. To change the levels, the
number of replicates or the seed, set *level*, *n_boot* or *seed* in the
:func:`irfCompute` call. *fevd.fevd* stays the shares of the least-squares
responses, so a band need not be centered on it, and the band edges at one
step need not sum to 1. *fevd.n_draws* is the number of replicates and
*fevd.bands_message* repeats *irf.bands_message*. Responses without
bootstrap bands (``n_boot=0``, or a VAR result for which :func:`irfCompute`
computes none) give point shares only.

A percentile band of a share always lies between 0 and 1. Its lower edge
is exactly 0 only when more than the tail fraction (1 - *level*)/2 of the
replicates have a share of exactly 0, as for the shares that the Cholesky
ordering fixes at the first step; the same holds, up to rounding, for an
upper edge of 1.
Otherwise the band of a share near 0 or 1 stops short of that limit, so
the bands suit shares clearly inside (0, 1) better than shares near 0 or
1 (Kilian and Lutkepohl 2017, section 12.5).

**Posterior results.** For posterior responses the shares are computed for
each draw and then summarized; *fevd.fevd* is the pointwise median and
*fevd.bands* the pointwise bands. Medians of shares need not sum exactly to
1; each draw's shares do. For :func:`bvarSvFit` results the shares use the
shock variances of the last sample period at every horizon. Responses of
:func:`tvpSvFit` results carry no shares, so :func:`fevdCompute` does not accept
them.

**Sign restrictions.** Only the restricted shocks are identified; the
other shocks are an arbitrary rotation, so their individual shares mean
nothing. The printout shows the identified shocks only, and
*fevd.shown_shocks* lists their columns. Within each draw the identified
shares plus the remaining shocks' combined share sum to 1.

**Shock size.** Variance shares need one-standard-deviation shocks, so
responses computed with ``shock_size="unit_own_impact"`` or a number are
rejected. The shares do not depend on the shock size: compute them from the
default responses, ``f = fevdCompute(irfCompute(fit, h));``. Responses from
:func:`tvpSvFit` results carry no variance shares at any shock size.

References
----------

- Kilian, L. (1998). Small-sample confidence intervals for impulse response functions. *Review of Economics and Statistics*, 80(2), 218-230.
- Kilian, L., and Lutkepohl, H. (2017). *Structural Vector Autoregressive Analysis*. Cambridge University Press. Chapters 4 and 12.
- Lutkepohl, H. (2005). *New Introduction to Multiple Time Series Analysis*. Springer. Section 2.3.3.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`irfCompute`, :func:`hdCompute`, :func:`plotIrf`

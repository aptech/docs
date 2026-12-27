fevdCompute
===========

Purpose
-------
Compute the forecast error variance decomposition from impulse responses.

Format
------

.. function:: fevd = fevdCompute(irf, quiet=0)

   :param irf: an instance of an :class:`irfResult` structure from :func:`irfCompute`.
       Use one-standard-deviation shocks.
   :type irf: struct

   :param quiet: Optional keyword, set to 1 to suppress printed output. Default = 0.
   :type quiet: scalar

   :return fevd: An instance of a :class:`fevdResult` structure containing:

       .. include:: include/fevdresult.rst

   :rtype fevd: struct

For :func:`varFit` and :func:`vecmFit`, the result contains point shares
only, even when the responses have confidence bands. With a Bayesian fit,
the table shows posterior medians and :func:`plotFevd` draws posterior means.
Use :func:`bandTable` for the medians and their available credible bands.

Examples
--------

Point shares from a VAR
+++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    y = selif(data, between(data[., "date"], "1960", "2020", "left"));

    fit = varFit(y, p=4, quiet=1);

    // Responses with 68% and 90% bootstrap bands (2,000 replicates)
    irf = irfCompute(fit, 12, quiet=1);

    fevd = fevdCompute(irf);
    plotFevd(fevd);

    // Shares of GDP growth's eight-quarter forecast error variance
    print fevd.fevd[7 * 3 + 1, .];

    // Point shares only. The covariance divisor leaves the shares unchanged.
    fit_ml = varFit(y, p=4, resid_cov="ml", quiet=1);
    irf_ml = irfCompute(fit_ml, 12, interval_method="none", quiet=1);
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
Each row of shares for a single model or draw sums to 1.

**Layout.** *fevd.fevd* has *h* · *m* rows: rows *b* · *m* + 1 to
(*b* + 1) · *m* hold the (*b* + 1)-step shares, so the first block is the
one-step decomposition.

**Classical results.** :func:`fevdCompute` uses the fitted responses from
impact through horizon *h* - 1, even with ``cumulative=1``. Changing the
response interval method leaves these shares unchanged.

**Posterior results.** Each draw gives a set of shares. *fevd.fevd* holds
the pointwise medians. With ``interval_method="posterior"``, *fevd.bands*
holds the credible bands. The medians need not sum to one. The posterior
means in *fevd.fevd_mean* do, and remain available with
``interval_method="none"``. Under zero restrictions, the means use the
same draw weights as the medians and bands.

For :func:`bvarSvFit` results the shares use the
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

.. seealso:: Functions :func:`irfCompute`, :func:`hdCompute`, :func:`plotFevd`, :func:`bandTable`

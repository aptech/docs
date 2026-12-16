mcmcDiagnostics
===============

Purpose
-------
Check whether the sampler behind a :func:`bvarSvFit` or :func:`tvpSvFit` result has converged.

Format
------

.. function:: dx = mcmcDiagnostics(result, rhat_threshold=1.01, min_ess=400, quiet=0)

   :param result: A result from :func:`bvarSvFit` or :func:`tvpSvFit`. The diagnostics read the kept draws stored in the result, so a fit loaded from a file works too.
   :type result: struct

   :param rhat_threshold: Optional keyword, strict upper bound on the maximum R-hat for convergence. Controls the convergence flag, warning count and printout. Must be at least 1. Default = 1.01.
   :type rhat_threshold: scalar

   :param min_ess: Optional keyword, strict lower bound on both minimum bulk and minimum tail effective sample size for convergence. Sets the ESS target for *dx.recommended_draws*. A value of 0 leaves that field empty. Default = 400.
   :type min_ess: scalar

   :param quiet: Optional keyword, set to 1 to suppress printed output. Default = 0.
   :type quiet: scalar

   :return dx: An instance of an :class:`mcmcDiagResult` structure containing:

       .. include:: include/mcmcdiagresult.rst

   :rtype dx: struct

Examples
--------

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    // Use 1960Q1-2019Q4 from the shipped vintage.
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));

    fit = bvarSvFit(data, p=2, lag1_prior_mean={ 0, 1, 1 }, quiet=1);
    dx = mcmcDiagnostics(fit);

    // A short run of the same model: 200 kept draws
    short_fit = bvarSvFit(data, p=2, lag1_prior_mean={ 0, 1, 1 }, n_draws=2000, quiet=1);
    dx = mcmcDiagnostics(short_fit, quiet=1);
    print "Converged:" dx.converged;
    print "Smallest ESS is for " $+ dx.min_ess_quantity;
    print "n_draws for an ESS of 400:" dx.recommended_draws;

Output:

::

    ================================================================================
    MCMC Convergence Diagnostics
    ================================================================================
    Status: PASS
      Max R-hat:       1.0028   PASS
      Min Bulk ESS:       799   PASS
      Min Tail ESS:      1228   PASS
      Smallest ESS for sigma2[1]
    ================================================================================
    SV Parameters
            phi_accept   mu_rhat  phi_rhat sig2_rhat
    ------------------------------------------------
    gdp_growth     0.844     1.000     1.000     1.001
    inflation     0.904     1.001     1.000     1.000
    fed_funds     0.852     1.000     1.002     1.003
    ================================================================================
    Converged:       0.0000000
    Smallest ESS is for sigma2[2]
    n_draws for an ESS of 400:       15074.000

Remarks
-------

The convergence flag is 1 only when the maximum R-hat is strictly below
*rhat_threshold* (default 1.01) and both the minimum bulk ESS and the
minimum tail ESS are strictly above *min_ess* (default 400). The keywords
set the convergence flag and the warning count as well as the printout.
For a :func:`bvarSvFit` result, *dx.n_warnings* also counts checks with fixed
limits, such as an acceptance rate below 0.20 or, with SSVS, an inclusion
probability between 0.40 and 0.60. These do not change *dx.converged*.
*dx.min_tail_ess* contains the computed minimum tail ESS. A short run often
fails the sample-size checks: run more draws.

*dx.recommended_draws* estimates how long a run would reach *min_ess*. It is a
value for *n_draws*, the sweeps after burn-in: *fit.n_draws* times *min_ess*
divided by the smallest ESS, rounded up. The projection assumes the same
sampling efficiency and the same *keep_every*. The field is empty when *min_ess*
is 0 or no ESS is measured.

For a :func:`bvarSvFit` result, *dx.min_ess_quantity* names a coefficient as
``B[i,j]``, row i of the coefficient matrix in equation j; ``alpha[i,j]`` is
minus the entry [i,j] of the matrix L, stored in *fit.alpha_draws* (columns
[2,1], [3,1], [3,2], ...); ``mu[i]``, ``phi[i]`` and ``sigma2[i]`` belong to shock i.

The diagnostics describe one fit. They do not compare fits with different seeds.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`mcmcDiagnosticsPrint`, :func:`bvarSvFit`, :func:`tvpSvFit`, :func:`varDiagnostics`

pitTest
=======

Purpose
-------
Density forecast calibration tests via the Probability Integral Transform.

Format
------

.. function:: pt = pitTest(sorted_draws, actual)
              pt = pitTest(sorted_draws, actual, n_bins=20)

   :param sorted_draws: sorted forecast draws. Each column is the draws for one observation, in ascending order; an unsorted column stops with a message naming it.
   :type sorted_draws: (n_draws)xN matrix

   :param actual: realized values.
   :type actual: Nx1 vector

   :param n_bins: Optional keyword, number of bins for chi-squared test. Default = 10.
   :type n_bins: scalar

   :param quiet: Optional keyword, set to 1 to suppress output. Default = 0.
   :type quiet: scalar

   :return pt: An instance of a :class:`pitResult` structure containing KS test, chi-squared test, Berkowitz test, and raw PIT values.
   :rtype pt: struct

Examples
--------

::

    new;
    library timeseries;

    // PIT calibration check
    pt = pitTest(sorted_draws, actual);

    print "KS test: stat=" pt.ks_stat "p=" pt.ks_p_value;
    print "Berkowitz: stat=" pt.berk_stat "p=" pt.berk_p_value;

    // PIT histogram (should be uniform if calibrated)
    counts = pitHistogram(pt.pit_values);

Remarks
-------

If the density forecast is correctly calibrated, the PIT values are
uniformly distributed on [0, 1]. Three tests are applied:

- **KS test:** Two-sided Kolmogorov-Smirnov test using the exact finite-sample distribution for a continuous uniform reference. The calculation takes longer on large samples.
- **Chi-squared test:** Binned goodness-of-fit against uniform.
- **Berkowitz test:** Tests both uniformity and serial independence of
  PITs via a likelihood ratio test on the probit-transformed values.

A well-calibrated forecast should have non-significant p-values for all
three tests.

The three tests assume one-step-ahead forecasts: for forecasts more than one
step ahead the PIT values of overlapping forecasts are serially correlated even
when the forecast is correct, so the tests reject too often.

The draws and outcomes must be free of missing values (a NaN counts as one)
and infinite values; such a value stops :func:`pitTest` with a message naming
the input and the row. The
Berkowitz test needs at least 10 dates: with fewer, its four fields are
missing values and the printed report says the test is unavailable.

Model
-----

The PIT value for observation :math:`t` is:

.. math::

   u_t = \hat{F}_t(y_t) = \frac{1}{S} \sum_{s=1}^{S} \mathbf{1}(\hat{y}_t^{(s)} \leq y_t)

where :math:`\hat{y}_t^{(s)}` are posterior predictive draws. If the density forecast is
correctly specified, :math:`u_t \sim U(0,1)` (Diebold, Gunther & Tay 1998).

Use enough predictive draws that PIT values of exactly zero or one are rare.
Before the probit transform, each PIT is bounded between :math:`10^{-8}`
and :math:`1-10^{-8}`.

**Berkowitz test.** The stationary Gaussian AR(1) likelihood includes the
marginal likelihood of the first observation. The reported mean is the
stationary mean. The likelihood-ratio p-value uses the upper tail of a
chi-square distribution with three degrees of freedom. The test uses the
probit-transformed PITs :math:`z_t = \Phi^{-1}(u_t)` and tests :math:`H_0: \mu = 0, \sigma = 1, \rho = 0`.


References
----------

- Diebold, F.X., T.A. Gunther, and A.S. Tay (1998). "Evaluating density forecasts with applications to financial risk management." *International Economic Review*, 39(4), 863-883.
- Berkowitz, J. (2001). "Testing density forecasts, with applications to risk management." *Journal of Business & Economic Statistics*, 19(4), 465-474.


Library
-------
timeseries

Source
------
scoring.src

.. seealso:: Functions :func:`pitHistogram`, :func:`fcScore`

dmTest
======

Purpose
-------
Diebold-Mariano test for equal predictive ability between two forecast models.

Format
------

.. function:: t = dmTest(loss_a, loss_b)
              t = dmTest(loss_a, loss_b, h=4)
              t = dmTest(loss_a, loss_b, h=4, variant="hac_hln_t")
              t = dmTest(log_score_a, log_score_b, input="score", variant="ag")

   :param loss_a: Losses or log scores for model A.
   :type loss_a: Nx1 vector

   :param loss_b: Corresponding losses or log scores for model B on the same dates.
   :type loss_b: Nx1 vector

   :param h: Optional keyword, forecast horizon of the errors (1 for one step ahead). It sets the lags in the variance and the small-sample correction. Default = 1.
   :type h: scalar

   :param input: Optional keyword, use ``"loss"`` for losses (lower is better) or ``"score"`` for log scores (higher is better). Default = ``"loss"``. This choice is independent of *variant*.
   :type input: string

   :param variant: Optional keyword, ``"hln"``, ``"hac_hln_t"``, ``"asymptotic"`` or ``"ag"`` (see Remarks). Default = ``"hln"`` for either input.
   :type variant: string

   :param quiet: Optional keyword, 1 to suppress printing. Default = 0.
   :type quiet: scalar

   :return t: An instance of an :class:`fcTestResult` structure containing *statistic*, *p_value* (two-sided), *p_value_one_sided* (upper tail) and *n_obs*.
   :rtype t: struct

Examples
--------

::

    new;
    library timeseries;

    // Squared errors of two 4-quarter-ahead forecasts on the same dates
    e_a = { 0.8, -0.4, 1.1, 0.2, -0.9, 0.6, 1.3, -0.2, 0.5, -0.7 };
    e_b = { 0.5, -0.6, 0.7, 0.4, -0.5, 0.3, 0.9, -0.4, 0.2, -0.3 };

    t = dmTest(e_a .^ 2, e_b .^ 2, h=4);

Remarks
-------

All variants subtract the second series from the first and test whether the
expected difference is zero. A positive statistic favors B for losses and A
for log scores. *p_value_one_sided* is the upper-tail probability.

**Variants.**

.. list-table::
   :widths: auto

   * - ``"hln"``
     - The Harvey, Leybourne & Newbold (1997) test: long-run variance with
       equal weights on the autocovariances up to lag *h* - 1, their
       small-sample correction, and a Student-t reference with *N* - 1
       degrees of freedom. When that variance is not positive, which can
       happen for multi-step forecasts in small samples, it is recomputed
       with Bartlett weights 1 - j/*h* over the same lags (Harvey, Leybourne
       & Whitehouse 2017). :func:`forecastEval` uses this variant.
   * - ``"hac_hln_t"``
     - Newey-West (Bartlett) variance with an automatically chosen
       bandwidth, the same correction and t reference. Suited to one-step
       comparisons where the loss differential is persistent.
   * - ``"asymptotic"``
     - Newey-West variance with an automatic bandwidth and a standard normal
       reference, as in Diebold & Mariano (1995) for large samples. *h* must
       still be valid but does not enter the test.
   * - ``"ag"``
     - Amisano-Giacomini uses uncentered products with Bartlett weights
       and a normal reference. Section 4 of Amisano and Giacomini (2007)
       leaves the truncation lag to the user. Here it is *h* - 1 for
       overlapping forecasts. A nonzero constant difference gives a
       nonzero statistic. Exact ties give statistic zero and two-sided
       p-value 1.

**When the difference is constant.**

Suppose model A has a loss of 1 and model B has a loss of 2 on every
date. Model A performed better on every date in the sample. The
difference has zero variance, so the three centered variants
(``"hln"``, ``"hac_hln_t"`` and ``"asymptotic"``) cannot assess statistical significance. They return neutral values by
convention. The statistic is 0, the two-sided p-value is 1 and the
upper-tail p-value is 0.5.

**A p-value of 1 in this case does not establish equal predictive accuracy.**

When zero variance causes this result, :func:`dmTest` prints the following
note unless you set ``quiet=1``.

    Note: The loss differential has zero variance. Statistical significance cannot be assessed. Neutral test values are reported.

For ``"ag"``, the note applies only to exact ties. A nonzero constant gap
still gives a nonzero statistic. Other neutral results can occur without
this note. For example, ``"hln"`` treats variation at the level of rounding
error as negligible, and ``"hac_hln_t"`` and ``"asymptotic"`` return neutral
values with only two pairs before estimating variance.

The two inputs must be free of missing values (a NaN counts as one) and infinite values;
such a value stops :func:`dmTest` with a message naming the input and the row.

Model
-----

.. math::

   DM = \frac{\bar{d}}{\sqrt{\hat\sigma^2_d / N}}, \qquad
   DM_{\text{HLN}} = DM \cdot \sqrt{\frac{N + 1 - 2h + h(h-1)/N}{N}}

For ``"hln"``, :math:`\hat\sigma^2_d = \hat\gamma_0 + 2\sum_{j=1}^{h-1}\hat\gamma_j`,
or :math:`\hat\gamma_0 + 2\sum_{j=1}^{h-1}(1 - j/h)\hat\gamma_j` when the first
is not positive, where :math:`\hat\gamma_j` are the sample autocovariances of
:math:`d_t` (divided by *N*).

References
----------

- Amisano, G. and R. Giacomini (2007). "Comparing density forecasts via weighted likelihood ratio tests." *Journal of Business & Economic Statistics*, 25(2), 177-190.
- Diebold, F.X. and R.S. Mariano (1995). "Comparing predictive accuracy." *Journal of Business & Economic Statistics*, 13(3), 253-263.
- Harvey, D., S. Leybourne, and P. Newbold (1997). "Testing the equality of prediction mean squared errors." *International Journal of Forecasting*, 13(2), 281-291.
- Harvey, D.I., S.J. Leybourne, and E.J. Whitehouse (2017). "Forecast evaluation tests and negative long-run variance estimates in small samples." *International Journal of Forecasting*, 33(4), 833-847.
- Newey, W.K. and K.D. West (1994). "Automatic lag selection in covariance matrix estimation." *Review of Economic Studies*, 61(4), 631-653.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`forecastEval`, :func:`cwTest`, :func:`mcsTest`, :func:`fcScore`

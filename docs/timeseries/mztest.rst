mzTest
======

Purpose
-------
Mincer-Zarnowitz test of forecast efficiency: regress the actual values on a constant and the forecasts, and test that the intercept is 0 and the slope is 1.

Format
------

.. function:: mz = mzTest(actual, forecast)
              mz = mzTest(actual, forecast, h=4)

   :param actual: realized values.
   :type actual: Nx1 vector

   :param forecast: point forecasts of the same dates.
   :type forecast: Nx1 vector

   :param h: Optional keyword, forecast horizon of the forecasts, a positive integer no larger than N. Default = 1. At *h* > 1 the rows must be in date order (see Remarks).
   :type h: scalar

   :param quiet: Optional keyword, set to 1 to suppress printing. Default = 0.
   :type quiet: scalar

   :return mz: An instance of a :class:`mzResult` structure.
   :rtype mz: struct

   .. list-table::
      :widths: auto

      * - mz.intercept
        - Scalar, intercept of the regression.
      * - mz.slope
        - Scalar, slope of the regression.
      * - mz.f_stat
        - Scalar, F statistic of the joint test that the intercept is 0 and the slope is 1.
      * - mz.p_value
        - Scalar, upper tail probability of the F distribution with 2 and *n_obs* - 2 degrees of freedom.
      * - mz.r_squared
        - Scalar, R-squared of the regression.
      * - mz.n_obs
        - Scalar, number of dates with both an actual and a forecast.

Examples
--------

Forecasts one and four quarters ahead
+++++++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + unemployment + fed_funds");
    y = selif(data, between(data[., "date"], "1960", "2020", "left"));

    // Refit three models at every start date from 1999Q4 and forecast
    // inflation 1 to 4 quarters ahead.
    var2 = varFit(y, p=2, quiet=1);
    bvar4 = bvarFit(y, p=4, quiet=1);
    models = forecastModel(var2, name="VAR(2)")
        | forecastModel(bvar4, name="BVAR(4)")
        | forecastModel("AR(1)");
    fe = forecastEval(y, models, target="inflation", train_end="1999-Q4", h=4, benchmark="AR(1)", quiet=1);

    // Each model has a block of h columns, in the order given. The BVAR's
    // 1-quarter forecasts are column 5 and its 4-quarter forecasts column 8.
    mz1 = mzTest(fe.actual[., 1], fe.forecasts[., 5]);
    mz4 = mzTest(fe.actual[., 4], fe.forecasts[., 8], h=4);

The test of the 4-quarter forecasts prints:

::

    Mincer-Zarnowitz forecast rationality test
    ================================================================================
      H0: intercept = 0, slope = 1 (rational forecast)
      Intercept:     1.9108    Slope:     0.0623
      F(2,75) =   22.332    p-value: 0.0000
      Newey-West covariance (Bartlett weights), 3 lags.
      R-squared:     0.0019    N: 77

Remarks
-------

**Reading the result.** A forecast that uses its information well has an
intercept of 0 and a slope of 1. A small *p_value* says that the average
forecast is off, or that the forecasts move too much or too little, or both. A
slope below 1 says the actual values move less than the forecasts do.

**The horizon.** Forecasts made every period for *h* periods ahead have errors
that overlap: neighbouring errors share *h* - 1 periods, so they are
correlated even when the forecast is efficient. Pass that *h*.

- At *h* = 1 the F statistic uses the usual least-squares covariance of the
  coefficients.
- At *h* > 1 it uses a Newey-West covariance with Bartlett weights through lag
  *h* - 1 and no small-sample correction. The intercept, slope and R-squared do
  not change with *h*.

Newey-West tests with few observations compared with *h* reject a true null
more often than their level says, so treat a *p_value* near the level with
care.

The lags count rows, so *h* - 1 matches the overlap when successive rows are one
period apart, as with ``step=1`` in :func:`forecastEval`.

**Missing values.** At *h* = 1 a date is dropped if either the actual or the
forecast is missing. At *h* > 1 missing values at the start or end of the
sample, such as outcomes not yet observed, are left out; a missing value between
observed dates stops ``mzTest`` with a message naming the input and the row,
because dropping it would join two dates that are not consecutive. The lags count
the rows used. A NaN counts as a missing value, and an infinite value stops with a
message naming the input and the row.

**When there is no result.** The regression needs at least three dates and a
forecast that is not constant. ``mzTest`` stops with an error if the inputs have
fewer than three rows, or if the forecast is constant over the dates used. If
fewer than three dates are left once missing values are out, every field except
*n_obs* is missing. At *h* > 1, *f_stat* and *p_value*
are also missing, and the report says why, when the Newey-West covariance is
singular (for example when all forecasts but one are equal).

Model
-----

.. math::

   y_t = a + b f_t + e_t, \qquad H_0: a = 0,\; b = 1

With :math:`\delta = (a, b-1)'` the estimates, :math:`V` their covariance and *n* = *n_obs*,

.. math::

   F = \frac{1}{2}\, \delta' V^{-1} \delta \sim F(2, n-2).

At *h* = 1, :math:`V = s^2 (X'X)^{-1}`. At *h* > 1,
:math:`V = (X'X)^{-1} S (X'X)^{-1}`, where, with
:math:`u_t = (1, f_t)'\, e_t`,

.. math::

   S = \sum_{t} u_t u_t' + \sum_{j=1}^{h-1} \left(1 - \frac{j}{h}\right) \sum_{t>j} \left(u_t u_{t-j}' + u_{t-j} u_t'\right).

References
----------

- Mincer, J. and V. Zarnowitz (1969). "The evaluation of economic forecasts." In *Economic Forecasts and Expectations*, NBER.
- Newey, W.K. and K.D. West (1987). "A simple, positive semi-definite, heteroskedasticity and autocorrelation consistent covariance matrix." *Econometrica*, 55(3), 703-708.

Library
-------
timeseries

Source
------
arima.src

.. seealso:: Functions :func:`forecastEval`, :func:`dmTest`, :func:`fcScore`

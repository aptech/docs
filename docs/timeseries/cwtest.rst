cwTest
======

Purpose
-------
Clark-West test for comparing nested forecast models.

Format
------

.. function:: t = cwTest(e_r, e_u, fc_r, fc_u, h=1, quiet=0)

   :param e_r: forecast errors from the restricted (simpler) model.
   :type e_r: Nx1 vector

   :param e_u: forecast errors from the unrestricted (larger) model.
   :type e_u: Nx1 vector

   :param fc_r: point forecasts from the restricted model.
   :type fc_r: Nx1 vector

   :param fc_u: point forecasts from the unrestricted model.
   :type fc_u: Nx1 vector

   :param h: Optional keyword, forecast horizon, an integer from 1 through N. Default = 1.
   :type h: scalar

   :param quiet: Optional keyword, set to 1 to suppress the printed report. Default = 0.
   :type quiet: scalar

   :return t: An instance of a :class:`testResult` structure.
   :rtype t: struct

Examples
--------

::

    new;
    library timeseries;

    // Restricted: AR(1), Unrestricted: VAR(4)
    t = cwTest(e_ar1, e_var4, fc_ar1, fc_var4);
    print "CW statistic:" t.statistic;
    print "p-value:" t.p_value;

Remarks
-------

The standard Diebold-Mariano test is biased in favor of the restricted model
when models are nested (Clark & West 2007). This test adjusts for the noise
in the unrestricted model's parameter estimates.

Model
-----

The Clark-West adjusted statistic adds a correction term for the noise in the
unrestricted model's forecasts:

.. math::

   \tilde{d}_t = (e_{R,t})^2 - \left[(e_{U,t})^2 - (\hat{y}_{R,t} - \hat{y}_{U,t})^2\right]

where :math:`e_R` and :math:`e_U` are forecast errors from the restricted and unrestricted
models, and the squared difference in forecasts corrects for the bias. The test statistic
is :math:`\bar{\tilde{d}}` divided by its standard error. At one step the standard error is the ordinary sample standard
error of the adjusted mean. At longer horizons it uses Bartlett weights
through lag *h* - 1. The report prints the horizon and lag count. Positive statistics
favor the unrestricted model in this one-sided test.

The four inputs must be free of missing values (a NaN counts as one) and
infinite values; such a value stops :func:`cwTest` with a message naming the
input and the row. When the adjusted
difference :math:`\tilde{d}_t` is zero at every date (identical models), the
result is neutral: statistic 0, two-sided p-value 1. When it is the same nonzero
value at every date, up to rounding error, its variance is zero and the test is
not defined: :func:`cwTest` stops with a message.


References
----------

- Clark, T.E. and K.D. West (2007). "Approximately normal tests for equal predictive accuracy in nested models." *Journal of Econometrics*, 138(1), 291-311.


Library
-------
timeseries

Source
------
scoring.src

.. seealso:: Functions :func:`dmTest`, :func:`mcsTest`

fcMetrics
=========

Purpose
-------
Compute forecast accuracy metrics: RMSE, MASE, and sMAPE.

Format
------

.. function:: { rmse_val, mase_val, smape_val } = fcMetrics(actual, predicted)
              { rmse_val, mase_val, smape_val } = fcMetrics(actual, predicted, train=y_train, period=12)

   :param actual: realized values. A date is dropped if either the actual or its forecast is missing.
   :type actual: Nx1 vector

   :param predicted: point forecasts.
   :type predicted: Nx1 vector

   :param train: Optional training series for the MASE scale. If omitted, MASE is missing.
   :type train: Tx1 vector

   :param period: Optional keyword, seasonal lag for the MASE denominator. An omitted or empty value uses 1. Supply a positive whole number; a value that equals a whole number to eight decimal places is accepted. With training data, the rounded lag must be shorter than the training series.
   :type period: scalar

   :return rmse_val: root mean squared error.
   :rtype rmse_val: scalar

   :return mase_val: mean absolute scaled error. Missing if *train* not provided.
   :rtype mase_val: scalar

   :return smape_val: symmetric mean absolute percentage error (0-200 scale).
   :rtype smape_val: scalar

Examples
--------

::

    new;
    library timeseries;

    // Two years of quarterly training data and two held-out quarters.
    y_train = {12, 18, 14, 16, 14, 22, 17, 19};
    actual = {16, 22};
    predicted = {15, 19};

    { rmse_val, mase_val, smape_val } = fcMetrics(actual, predicted,
        train=y_train, period=4);

    print "RMSE:" rmse_val;
    print "MASE:" mase_val;
    print "sMAPE:" smape_val;

The absolute errors are 1 and 3, so their mean is 2. The average absolute
change from the same quarter one year earlier in the training data is 3.
MASE is therefore 2/3. Repeating last year's values, 14 and 22, would give
a smaller mean absolute error of 1 on these same two quarters.

Without Training Data
+++++++++++++++++++++

::

    new;
    library timeseries;

    actual = {16, 22};
    predicted = {15, 19};

    { rmse_val, mase_val, smape_val } = fcMetrics(actual, predicted);

    print "RMSE:" rmse_val;
    print "sMAPE:" smape_val;
    // mase_val is missing without training data.

Remarks
-------

Align the two vectors by date before calling ``fcMetrics``. Each row with a
missing actual or forecast is dropped. If no pairs remain, all three scores
are missing. An infinite value in any input series stops the call and the
message identifies the input and row.

- **RMSE** measures error in the units of the actual values.
- **MASE** divides the mean absolute forecast error by the mean absolute
  change over *period* steps in the training series. With a positive scale,
  MASE below 1 means the mean absolute forecast error is smaller than that
  training scale. To compare forecasts, score them on the same held-out dates.
- **sMAPE** ranges from 0 to 200 percent. A pair of zeros contributes zero.

To keep the number of matched dates with the scores, use :func:`fcScore`
and read the result's ``n_obs`` field. Set ``quiet=1`` to suppress its table.
Two models can have the same count but use different dates.

Comparing models with arimaCompare
++++++++++++++++++++++++++++++++++

The ``arimaCompare`` table shows AICc, N, RMSE, MASE and sMAPE for each model.
Each model is scored on its own dates with both an actual and a forecast, so N
can differ between rows. A missing actual drops the date for every model.

N = 0 means the model has no paired dates. Its three scores appear as dashes.
The line ``No forecasts: <name>`` means that model has a missing forecast for
every held-out period. Other models keep their own dates and scores.


Model
-----

In the formulas, *T* counts the matched dates, *s* is the seasonal lag,
and :math:`T_{\text{train}}` is the length of the training series.

.. math::

   \text{RMSE} &= \sqrt{\frac{1}{T} \sum_{t=1}^{T} (y_t - \hat{y}_t)^2} \\
   \text{MASE} &= \frac{\frac{1}{T} \sum_{t=1}^{T} |y_t - \hat{y}_t|}{\frac{1}{T_{\text{train}} - s} \sum_{t=s+1}^{T_{\text{train}}} |y_t^{\text{train}} - y_{t-s}^{\text{train}}|} \\
   \text{sMAPE} &= \frac{200}{T} \sum_{t=1}^{T} \frac{|y_t - \hat{y}_t|}{|y_t| + |\hat{y}_t|}

MASE is missing if a training value used in a lagged difference is missing.
If the training scale is zero, MASE is zero for a perfect forecast and
missing otherwise.

References
----------

- Hyndman, R.J. and A.B. Koehler (2006). "Another look at measures of forecast accuracy." *International Journal of Forecasting*, 22(4), 679-688.


Library
-------
timeseries

Source
------
arima.src

.. seealso:: Functions :func:`fcScore`

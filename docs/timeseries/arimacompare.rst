arimaCompare
============

Purpose
-------
Print one table that compares forecasts of the same held-out sample from
several models: AICc, RMSE, MASE and sMAPE.

Format
------

.. function:: arimaCompare(model_names, aiccs, forecasts, actual, train)
              arimaCompare(model_names, aiccs, forecasts, actual, train, period=12)
              arimaCompare(model_names, aiccs, forecasts, actual, train, title="Holdout 2015-2019")

   :param model_names: one name for each model.
   :type model_names: Mx1 string array

   :param aiccs: the AICc of each model's fit to the training data. Use a
                 missing value (``miss()``) for a forecast with no AICc.
   :type aiccs: Mx1 vector

   :param forecasts: the point forecasts, one column per model, in the order of
                     *model_names*.
   :type forecasts: hxM matrix

   :param actual: the values that occurred in the forecast periods.
   :type actual: hx1 vector

   :param train: the training series. It scales MASE.
   :type train: Tx1 vector

   :param period: Optional keyword, the seasonal lag of the MASE denominator.
                  Default = 1.
   :type period: positive integer scalar

   :param title: Optional keyword, a line printed above the table, for example
                 to name the held-out sample. Default = no title.
   :type title: string

Remarks
-------

The function prints the table and returns nothing. For each model, *N* is the
number of periods with both an actual value and a forecast, and RMSE, MASE and
sMAPE are computed over those periods as in :func:`arimaFcScore`. Models with
different *N* are scored on different periods, so their scores do not compare
directly. A model with no forecasts at all is listed above the table.

AICc values compare only between models fitted to the same series with the
same transformation and the same differencing, and values from ETS and ARIMA
fits are on different likelihood scales. Compare such models by the held-out
scores.

Example
-------

Two ARIMA models and a no-change forecast of the last 10 years of the Nile
series:

::

    new;
    library timeseries;

    data = loadd(getGAUSSHome("pkgs/timeseries/examples/data/nile.csv"), "Flow");
    train = data[1:90, .];
    actual = data[91:100, .];
    h = rows(actual);

    struct arimaResult fit_111, fit_011;
    fit_111 = arimaFit(train, 1, 1, 1, quiet=1);
    fit_011 = arimaFit(train, 0, 1, 1, quiet=1);

    struct forecastResult fc_111, fc_011;
    fc_111 = arimaForecast(fit_111, h);
    fc_011 = arimaForecast(fit_011, h);

    // A no-change forecast: every year equals the last training value.
    naive = asMatrix(train[rows(train)]) * ones(h, 1);

    // The no-change forecast has no AICc: give a missing value.
    arimaCompare("ARIMA(1,1,1)" $| "ARIMA(0,1,1)" $| "No change",
        fit_111.aicc | fit_011.aicc | miss(),
        fc_111.forecasts ~ fc_011.forecasts ~ naive,
        actual, train, title="Nile, 1961-1970 held out");

::

    Model comparison
    ================================================================================
    Nile, 1961-1970 held out
    Forecast accuracy over 10 held-out periods; lower is better.
    AICc is from each model's fit to the training data.

    Model            AICc   N   RMSE   MASE  sMAPE (%)
    --------------------------------------------------
    ARIMA(1,1,1)  1140.04  10  142.7  0.892      13.44
    ARIMA(0,1,1)  1141.81  10  141.6  0.856      12.90
    No change           -  10  153.0  0.968      14.63

ARIMA(0,1,1) has the slightly higher AICc and the smaller errors on the
held-out years.

Library
-------
timeseries

Source
------
arima.src

.. seealso:: Functions :func:`arimaFcScore`, :func:`fcScore`, :func:`forecastEval`

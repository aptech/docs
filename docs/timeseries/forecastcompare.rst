forecastCompare
===============

Purpose
-------
Put the forecasts of a least-squares VAR and two Bayesian VARs of the same data side by side, for one variable: a table of forecast means and a result that :func:`plotForecastCompare` draws.

Format
------

.. function:: cmp = forecastCompare(ols_fit, ols_fc, first_fit, first_fc, second_fit, second_fc, variable="", units="", model_names={ "OLS VAR", "First BVAR", "Second BVAR" }, label="Forecast comparison", quiet=0)

   :param ols_fit: a :func:`varFit` result.
   :type ols_fit: struct varResult

   :param ols_fc: its forecast from :func:`varForecast`.
   :type ols_fc: struct forecastResult

   :param first_fit: a :func:`bvarFit` result.
   :type first_fit: struct bvarResult

   :param first_fc: its forecast from :func:`bvarForecast`.
   :type first_fc: struct bvarForecastResult

   :param second_fit: a second :func:`bvarFit` result.
   :type second_fit: struct bvarResult

   :param second_fc: its forecast from :func:`bvarForecast`.
   :type second_fc: struct bvarForecastResult

   :param variable: Required keyword, name of the variable to compare.
   :type variable: string

   :param units: Required keyword, units of that variable, printed with the table.
   :type units: string

   :param model_names: Optional keyword, three different model names for the table and plots.
   :type model_names: 3x1 string array

   :param label: Optional keyword, title of the printed table. Default = ``"Forecast comparison"``.
   :type label: string

   :param quiet: Optional keyword, set to 1 to suppress printing. Default = 0.
   :type quiet: scalar

   :return cmp: An instance of a :class:`forecastComparison` structure (see below).
   :rtype cmp: struct

Examples
--------

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/uk_inflation_panel.csv");
    panel = loadd(
        fname,
        "date(Quarter) + CPIInflation + GDPGrowth + WageGrowth + BankRate + SterlingChange"
    );

    // Each variable's prior mean for its own first lag.
    prior_centers = { 0.8, 0, 0.8, 1, 0 };

    ols_fit = varFit(panel, p=4, quiet=1);
    loose = bvarFit(panel, p=4, lag1_prior_mean=prior_centers, overall_tightness=1, quiet=1);
    tight = bvarFit(panel, p=4, lag1_prior_mean=prior_centers, overall_tightness=0.1, quiet=1);

    // Forecast 12 quarters with each model.
    ols_fc = varForecast(ols_fit, 12, level=0.90, quiet=1);
    loose_fc = bvarForecast(loose, 12, quiet=1);
    tight_fc = bvarForecast(tight, 12, quiet=1);

    struct forecastComparison cmp;
    cmp = forecastCompare(
        ols_fit, ols_fc,
        loose, loose_fc,
        tight, tight_fc,
        model_names={ "OLS VAR", "Loose BVAR", "Tight BVAR" },
        variable="CPIInflation",
        units="percent, change on a year earlier"
    );

    plotForecastCompare(cmp, target=2, target_label="2% target", history=24);

The table is:

::

    Forecast comparison: CPIInflation
    ================================================================================
    Estimation sample: 2001Q1-2026Q2, 102 quarters (98 used after 4 lags)
    Forecast means (percent, change on a year earlier)

    Quarter  OLS VAR  Loose BVAR  Tight BVAR
    ----------------------------------------
    2026Q3      2.44        2.47        2.52
    2026Q4      2.50        2.42        2.35
    2027Q1      2.31        2.19        2.20
    2027Q2      2.13        1.99        2.09
    2027Q3      1.97        1.84        2.04
    2027Q4      1.81        1.73        2.02
    2028Q1      1.76        1.70        2.03
    2028Q2      1.73        1.70        2.04
    2028Q3      1.77        1.76        2.07
    2028Q4      1.82        1.83        2.10
    2029Q1      1.87        1.90        2.14
    2029Q2      1.92        1.97        2.18

    BVAR means average the simulated forecast paths.
    Loose BVAR: 5,000 paths, seed 42. Tight BVAR: 5,000 paths, seed 42.

Remarks
-------

**What must match.** The data must have dates. The three fits must use the same
data, variable order, lag order, intercept and extra regressors, and the three forecasts the
same horizon and future regressor values. The two Bayesian VAR forecasts must
have the same interval levels. Each forecast must be the one its fit gives:
``forecastCompare`` computes the forecasts again and stops if they differ.

The comparison is descriptive. It computes no accuracy score and no test; for
those, use :func:`forecastEval`.

**Intervals.** The OLS VAR interval reflects future shocks only, with the
coefficients held at their estimates. The Bayesian VAR bands also reflect
uncertainty about the coefficients and the error covariance. They are not
directly comparable in width.

**Related procedures.**

- ``forecastComparePrint(cmp)`` prints the table again.
- ``change = forecastCompareChange(baseline, alternative, difference_units="percentage points")``
  compares two comparisons of the same data that differ in their regressors,
  and returns the change in each model's forecast mean and interval width.
- ``plotForecastCompare(cmp)`` plots the forecast means and the two fan charts.
  Optional keywords: *target* and *target_label* (a horizontal line),
  *history* (periods of data shown, default 24), *output_dir* (write the
  figures and CSV tables there) and *save_struct* (default 1: also save the
  comparison there as ``briefing.fsr``).

forecastComparison
++++++++++++++++++

.. list-table::
   :widths: auto

   * - variable, units, label, model_names
     - The inputs of the call.
   * - forecast_dates, period_labels, freq
     - Forecast dates, their labels and the frequency of the data.
   * - means
     - hx3 forecast means: OLS VAR, first Bayesian VAR, second Bayesian VAR.
   * - medians
     - hx2 forecast medians of the two Bayesian VARs.
   * - lower, upper
     - Interval bounds, one column for each interval, in the order of *interval_levels*.
   * - interval_levels, interval_names, interval_semantics
     - The level, model name and kind of each interval.
   * - level
     - The Bayesian VAR interval levels.
   * - variable_index
     - Column of *variable* in the data.
   * - xreg_names
     - Names of the extra regressors, ``""`` when there are none.
   * - ols_fit, ols_forecast, first_fit, first_forecast, second_fit, second_forecast
     - The inputs, kept so that a saved comparison can be checked and plotted later.

Library
-------
timeseries

Source
------
forecast_compare.src

.. seealso:: Functions :func:`forecastEval`, :func:`varForecast`, :func:`bvarForecast`, :func:`varFit`, :func:`bvarFit`

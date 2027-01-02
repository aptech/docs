plotScenarioCompare
===================

Purpose
-------
Compare the forecast paths under two sets of assumptions, or plot the
expected difference between them.

Format
------

.. function:: plotScenarioCompare(sc)
              plotScenarioCompare(sc, variable="gdp", plot_type="difference")
              plotScenarioCompare(sc, variable=vars, titles=labels, y_label="log points")

   :param sc: Result of :func:`scenarioCompare`.
   :type sc: struct

   :param variable: Optional keyword. Select variables by name or column
       number in display order. The default uses the variables selected
       for the comparison report. Select each variable at most once.
   :type variable: string, string array or vector

   :param titles: Optional keyword. Supply one title per panel in display
       order. The default uses the variable names.
   :type titles: string or string array

   :param y_label: Optional keyword. A single unit label for all panels.
       The default uses *sc.units*. A shared nonempty label also gives
       the panels a common vertical scale.
   :type y_label: string

   :param plot_type: Optional keyword. Use "paths" for the two scenarios
       or "difference" for the expected gap. Default = "paths".
   :type plot_type: string

Examples
--------

Compare a rate cut with a constant rate
+++++++++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/fred_qd_medium_dated.csv");
    data = loadd(fname);
    fit = bvarFit(data, p=3, n_draws=2000, quiet=1);

    // Hold the funds rate at its last value or lower it by one percentage point.
    last_rate = data[rows(data), "ffr"];
    hold = scenarioPath(fit, 8, "ffr", last_rate);
    cut = scenarioPath(fit, 8, "ffr", last_rate - 1);

    sc = scenarioCompare(fit, hold, cut, names={"Hold","Cut"},
        variable={"defl","gdp"}, units="log points q/q", quiet=1);

    plotScenarioCompare(sc, titles={"GDP deflator inflation","Real GDP growth"});

    plotScenarioCompare(sc, variable="gdp", plot_type="difference");

The first figure shows recent observations and both predictive medians.
The second shows expected GDP growth under Cut minus expected GDP growth
under Hold. A negative gap means lower expected growth under Cut.

Remarks
-------

**Paths.** The plotted predictive intervals include future shocks. A
variable fixed at every forecast step in a scenario has no shaded
interval for that scenario.

**Difference.** For a Bayesian VAR, the comparison subtracts the two
expected paths within each posterior draw. The figure shows the median
and a credible interval for those differences. Subtracting the two
predictive medians can give another answer. With fixed coefficients the
plot shows a single expected difference and a zero reference line.

Both views use the first level in *sc.level*. With the default levels
of 68% and 90%, the plot uses 68%. To display 90%, pass *level=0.90*
to :func:`scenarioCompare`. The comparison describes forecasts conditional
on the assumptions. It does not establish a causal policy effect.

Library
-------
timeseries

Source
------
scenario_plot.src

.. seealso:: Functions :func:`scenarioPath`, :func:`condForecast`, :func:`scenarioCompare`

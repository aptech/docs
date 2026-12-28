plotHd
======

Purpose
-------
Plot a historical decomposition: how much each structural shock moved each
variable away from its baseline, period by period.

Format
------

.. function:: plotHd(hd)
              plotHd(hd, vars=names)
              plotHd(hd, history=40)
              plotHd(hd, start="2000")

   :param hd: An instance of an :class:`hdResult` structure from :func:`hdCompute`.
   :type hd: struct

   :param vars: Optional keyword, the variables to draw, one panel each, in the
       order given: a string array of variable names or a vector of column
       numbers. A name or number may appear once. Default: every variable.
   :type vars: string array or vector

   :param history: Optional keyword, number of final periods shown.
       Default: every period.
   :type history: scalar

   :param start: Optional keyword, first date shown, for dated data:
       ``"1990"``, ``"1990-06"`` or ``"2008-Q1"``. Give *history* or *start*,
       not both.
   :type start: string

Examples
--------

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    y = selif(data, between(data[., "date"], "1960", "2020", "left"));

    fit = varFit(y, p=4, quiet=1);
    hd = hdCompute(fit, quiet=1);

    // Every variable, all periods
    plotHd(hd);

    // The funds rate and inflation since 2000
    plotHd(hd, vars="fed_funds" $| "inflation", start="2000");

Remarks
-------

**Bars.** Each color is one shock. The height of a bar is the effect on the
variable in that period of every shock of that kind since the start of the
sample. Positive effects stack up from zero and negative effects stack down.

With more than seven shocks in a plot of up to six variables, the five shocks
with the largest effects in the periods and variables shown have their own
color, and *Others*, in grey, is the sum of the rest. With seven or more
variables shown, every shock has its own color.

**Line.** The black line is the data minus the baseline, which equals the sum
of the bars. The baseline is *hd.initial*, the path without the shocks.

In the first periods the effects are small because few shocks have happened
since the start of the sample.

For a :func:`bvarFit` result the plot shows the decomposition at the posterior
mean parameters, *hd.hd*. It draws no bands; for posterior bands call
``hdCompute(fit, bands=1)`` and then :func:`bandTable`.

The time axis shows years when the data had a date column, otherwise the
observation number, where 1 is the first period after the lags.

Each call opens its own graph window.

**Moving from TSMT 4.1.** GAUSS ignores case, so this name matches the former
``plotHD(sOut)``. Pass an :class:`hdResult` from :func:`hdCompute`.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`hdCompute`, :func:`plotFevd`, :func:`plotIrf`, :func:`bandTable`

plotFevd
========

Purpose
-------
Plot each shock's share of forecast error variance as a stacked area.
Each panel shows one variable. At every horizon the shares total 100%.

Format
------

.. function:: plotFevd(fevd)

   :param fevd: An instance of a :class:`fevdResult` structure from :func:`fevdCompute`.
   :type fevd: struct

Examples
--------

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    y = selif(data, between(data[., "date"], "1960", "2020", "left"));

    fit = varFit(y, p=4, quiet=1);
    fevd = fevdCompute(irfCompute(fit, 12, interval_method="none"), quiet=1);
    plotFevd(fevd);

    bfit = bvarFit(y, p=4, quiet=1);
    bfevd = fevdCompute(irfCompute(bfit, 12), quiet=1);
    plotFevd(bfevd);

Remarks
-------

Read the thickness of each colored area in percentage points. Horizon 1
shows the one-step forecast error. The legend names the shocks.
A chart with more than one panel opens in a new graph window.

For :func:`varFit` and :func:`vecmFit`, the plot uses the point shares in
*fevd.fevd*. For :func:`bvarFit` and :func:`bvarSvFit`, it uses
*fevd.fevd_mean*. Each draw gives shares that sum to one. Averaging
those shares with the posterior draw weights preserves that total.
The pointwise medians in *fevd.fevd* can sum to more or less than one.
Use :func:`bandTable` for medians and any stored credible bands.

With sign restrictions, the named areas follow *fevd.shown_shocks* in order.
The light grey area on top shows the total share of the unidentified shocks.
If no shock is identified, this area covers the full 100%.

The data tell us about the total, but the restrictions leave the split
among these shocks arbitrary, so their mean shares tend to be nearly equal.
Add restrictions for a shock to give it its own area.

**Moving from TSMT 4.1.** GAUSS ignores case, so this name matches the
former ``plotFEVD(sOut)``. Pass a :class:`fevdResult` from :func:`fevdCompute`.
The shares differ because 4.1 normalized across variables. The current
calculation normalizes across shocks for each variable and horizon.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`fevdCompute`, :func:`irfCompute`, :func:`plotIrf`, :func:`bandTable`

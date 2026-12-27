plotIrf
=======

Purpose
-------
Plot impulse responses or cumulative responses in a grid, with any
stored bands. Use :func:`plotFevd` to plot variance shares.

Format
------

.. function:: plotIrf(irf)
              plotIrf(irf, plot_type="cirf")
              plotIrf(irf, shock="fed_funds")

   :param irf: an instance of an :class:`irfResult` structure from :func:`irfCompute`.
   :type irf: struct

   :param plot_type: Optional keyword, what to plot:

       .. list-table::
           :widths: auto

           * - "irf"
             - Responses.
           * - "cirf"
             - Cumulative responses. Compute *irf* with ``cumulative=1``.

       Default = "cirf" when *irf* was computed with ``cumulative=1``, otherwise "irf".

   :type plot_type: string

   :param shock: Optional keyword, the shocks to plot, by name (*irf.shock_names*) or by number. Names match ignoring case; an exact match comes first. A string array or a vector selects several. Default = every shock, or only the restricted shocks under sign identification.
   :type shock: string, string array, scalar or vector

   :param response: Optional keyword. Select response variables by name or number, as for *shock*. The default shows every response.
   :type response: string, string array, scalar or vector

   :param level: Optional keyword. Choose one or more distinct levels stored in *irf.level*. The default shows all available bands.
   :type level: scalar or vector

   :param output_dir: Optional keyword. Save the figure to *irf.png* or *cirf.png* in this folder, creating the folder if needed and replacing a file of the same name. The default only displays the figure.
   :type output_dir: string

Examples
--------

Responses from a VAR
++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    y = selif(data, between(data[., "date"], "1960", "2020", "left"));

    fit = varFit(y, p=4, quiet=1);
    irf = irfCompute(fit, 20, quiet=1);

    // 3 x 3 grid: one row per variable, one column per shock
    plotIrf(irf);

    // One column: the responses to the funds rate shock. With recursive
    // identification each shock is named after its variable.
    plotIrf(irf, shock="fed_funds");

Posterior bands and a sign-restricted shock
+++++++++++++++++++++++++++++++++++++++++++

::

    bfit = bvarFit(y, p=4, quiet=1);

    signs = signRestrictions(
        { "fed_funds"     "monetary" "0:4" "+",
          "inflation"     "monetary" "0:4" "-" }
    );
    irf = irfCompute(bfit, 20, restrictions=signs, cumulative=1, quiet=1);

    // One column: the cumulative responses to the monetary shock, because
    // irf was computed with cumulative=1. The running sum of gdp_growth is
    // the response of the GDP level; for fed_funds, a level, read the
    // responses themselves (below).
    plotIrf(irf);

    // The responses themselves
    plotIrf(irf, plot_type="irf");

Save to file
++++++++++++

::

    plotIrf(irf);
    plotSave("irf_grid.png", { 900, 900 });

Remarks
-------

**Grid layout.** Row *i*, column *j* shows the response of variable *i* to
shock *j*. Each panel is titled "variable ← shock" using the variable and
shock names stored in *irf*; titles of cumulative responses end with
"(cumulative)". Under sign identification only the restricted shocks are
plotted.

**Bands.** The line shows the posterior median for a Bayesian fit or the
point response for a classical fit. Shading shows the stored credible
or confidence bands, with darker shading for narrower bands. A dashed
gray line marks zero.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`irfCompute`, :func:`plotFevd`, :func:`bandTable`

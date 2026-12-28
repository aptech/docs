svarControlCreate
=================

Purpose
-------
Create an :class:`svarControl` structure with the settings for sign and zero
restrictions in :func:`irfCompute`: the rotation sampler and the prior for zero
restrictions.

Format
------

.. function:: ctl = svarControlCreate()

   :return ctl: An instance of an :class:`svarControl` structure with the following members:

       .. include:: include/svarcontrol.rst

   :rtype ctl: struct

Examples
--------

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    y = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    // Use 1960Q1-2019Q4 from the shipped vintage.
    y = selif(y, between(y[., "date"], "1960", "2020", "left"));

    fit = bvarFit(y, p=4, quiet=1);

    // A monetary shock raises the funds rate and lowers inflation for a year,
    // and moves GDP growth only from the next quarter.
    signs = signRestrictions({ "fed_funds"  "monetary" "0:3" "+",
                               "inflation"  "monetary" "0:3" "-",
                               "gdp_growth" "monetary" "0"   "0" });

    // Put the prior on the structural coefficients
    ctl = svarControlCreate();
    ctl.zero_weights = "structural";

    irf = irfCompute(fit, 20, restrictions=signs, ctl=ctl);

Remarks
-------

Sign and zero restrictions are given to :func:`irfCompute` with
``restrictions=`` (see :func:`signRestrictions`).

Narrative restrictions are not available in this release:
:func:`irfCompute` refuses a control whose *narrative_restr* is not empty.

References
----------

- Arias, J.E., J.F. Rubio-Ramirez and D.F. Waggoner (2018). "Inference based on structural vector autoregressions identified with sign and zero restrictions: theory and applications." *Econometrica*, 86(2), 685-720.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`irfCompute`, :func:`signRestrictions`

varControlCreate
================

Purpose
-------
Create a :class:`varControl` structure with default values.

Format
------

.. function:: ctl = varControlCreate()

   :return ctl: An instance of a :class:`varControl` structure with the following default values:

       .. include:: include/varcontrol.rst

   :rtype ctl: struct

Examples
--------

::

    new;
    library timeseries;

    struct varControl ctl;
    ctl = varControlCreate();

    // Remove the constant
    ctl.p = 4;
    ctl.const = 0;
    ctl.trend = 1;
    ctl.resid_cov = "ml";

    data = loadd(getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv"));
    // Use 1960Q1-2019Q4 from the shipped vintage.
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));
    result = varFit(data, ctl=ctl);

Remarks
-------

Pass the control with ``ctl=ctl``. Each keyword you supply overrides the
matching field for this call. For example, if ``ctl.p = 1``, then
``varFit(data, ctl=ctl, p=4)`` fits four lags and leaves ``ctl.p`` at 1.
Omitted settings come from *ctl*. Pass *dates* and *freq* separately.

The covariance choice affects uncertainty and structural outputs as
described in :func:`varFit`. Likelihood and information criteria always use
ML. The same input checks apply.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`varFit`

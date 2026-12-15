etsControlCreate
================

Purpose
-------
Create an :class:`etsControl` structure with default values.

Format
------

.. function:: ctl = etsControlCreate()

   :return ctl: An instance of an :class:`etsControl` structure with the following default values:

       .. include:: include/etscontrol.rst

   :rtype ctl: struct

Examples
--------

::

    new;
    library timeseries;

    ctl = etsControlCreate();
    ctl.period = 12;
    ctl.model = "AAdA";     // additive error, damped trend, additive season
    ctl.max_iters = 5000;

    y = loadd(getGAUSSHome("pkgs/timeseries/examples/data/usaccdeaths.csv"));
    result = etsFit(y, ctl=ctl);

Remarks
-------

Each member except *optimizer_scale_policy* is also a keyword of
:func:`etsFit` and :func:`autoEts`, so most programs do not need this
structure. It is useful when many calls share the same settings. A keyword
given together with *ctl* overrides the member for that call.

Library
-------
timeseries

Source
------
arima.src

.. seealso:: Functions :func:`etsFit`, :func:`autoEts`

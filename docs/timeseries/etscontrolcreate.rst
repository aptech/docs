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
    ctl.error = 0;      // additive error
    ctl.trend = 2;      // damped trend
    ctl.season = 1;     // additive seasonality

Remarks
-------

-1, the default, in either ``ctl.trend`` or ``ctl.season`` hands the whole
choice of model to :func:`autoEts`. For a fixed model set both to a value of 0
or more. Use :func:`etsFit` with this structure for a fixed model, or call
:func:`autoEts` directly for automatic model selection.

Library
-------
timeseries

Source
------
arima.src

.. seealso:: Functions :func:`etsFit`, :func:`autoEts`

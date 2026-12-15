vecmControlCreate
=================

Purpose
-------
Create a :class:`vecmControl` structure with default settings. It is needed only to pass your own regressors to :func:`vecmFit`.

Format
------

.. function:: ctl = vecmControlCreate()

   :return ctl: An instance of a :class:`vecmControl` structure with the members:

       .. include:: include/vecmcontrol.rst

   :rtype ctl: struct

Examples
--------

Add a step dummy that is 1 from 1990Q1 (data row 41) to every equation:

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/canada.csv");
    y = loadd(fname);

    struct vecmControl ctl;
    ctl = vecmControlCreate();
    ctl.p = 2;
    ctl.det_case = 3;
    ctl.xreg = zeros(40, 1) | ones(44, 1);

    struct vecmResult vr;
    vr = vecmFit(y, 1, ctl=ctl);

    // Coefficients of the dummy, one row per equation
    print vr.phi_exo;

Remarks
-------

Each member is also a keyword of :func:`vecmFit`, so most programs do not need
this structure: the fit above is
``vecmFit(y, 1, p=2, xreg=zeros(40, 1) | ones(44, 1))``. The structure is
useful when many calls share the same settings. A keyword given together with
*ctl* overrides the member for that call. ``season`` is not a member of the
structure; pass it as a keyword together with *ctl*.

A fit with regressors can be passed to :func:`irfCompute`,
:func:`vecmDiagnostics`, :func:`vecmToVar` and :func:`vecmForecast`, which
needs the future values of the regressors in *xreg_future*.
:func:`vecmBetaTest`, :func:`vecmAlphaTest` and :func:`vecmBootstrap` refuse
it.

Library
-------
timeseries

Source
------
vecm.src

.. seealso:: Functions :func:`vecmFit`

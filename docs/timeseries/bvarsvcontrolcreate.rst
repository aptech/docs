bvarSvControlCreate
===================

Purpose
-------
Create a :class:`bvarSvControl` structure with default values.

The lag order starts empty. Set ``ctl.p`` or pass ``p=`` when fitting. A control
saved to a file by an earlier release must be created again, because its fields
have changed.

Format
------

.. function:: ctl = bvarSvControlCreate()

   :return ctl: An instance of a :class:`bvarSvControl` structure with the following default values:

       .. include:: include/bvarsvcontrol.rst

   :rtype ctl: struct

Examples
--------

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    // Use 1960Q1-2019Q4 from the shipped vintage.
    data = selif(data, between(data[., "date"], "1960", "2020", "left"));

    struct bvarSvControl ctl;
    ctl = bvarSvControlCreate();
    ctl.p = 2;
    // Growth is centered at 0; persistent inflation and the funds rate at 1.
    ctl.lag1_prior_mean = { 0, 1, 1 };
    // Keep one draw in 20 of 40,000 sweeps, again 2,000 draws.
    ctl.n_draws = 40000;
    ctl.keep_every = 20;
    ctl.level = { 0.68, 0.90 };
    ctl.quiet = 1;

    fit = bvarSvFit(data, ctl=ctl);
    print "Kept draws:" fit.n_kept;

    // 90% interval of each coefficient in the funds rate equation
    print fit.b_bands[2].lower[., 3] ~ fit.b_median[., 3] ~ fit.b_bands[2].upper[., 3];

Output:

::

    Kept draws:       2000.0000

         -0.13491614     -0.079522241     -0.031649914
        0.0085519912      0.017989466      0.029597421
        0.0026735406      0.013278524      0.026854883
           1.2494922        1.3339567        1.4185024
        0.0040981498      0.011328356      0.019098211
       -0.0094563036   -8.6154946e-05      0.010229406
         -0.43193866      -0.34643587      -0.26337244

Remarks
-------

A keyword given to :func:`bvarSvFit` together with *ctl* overrides that field for
the call; *ctl* itself is not changed.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`bvarSvFit`

svForecastControlCreate
=======================

Purpose
-------
Create an :class:`svForecastControl` structure with default values for
:func:`bvarSvForecast` and :func:`tvpSvForecast`.

Format
------

.. function:: ctl = svForecastControlCreate()

   :return ctl: An instance of an :class:`svForecastControl` structure with the following default values:

       .. include:: include/svforecastcontrol.rst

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

    // Growth is centered at 0; persistent inflation and the funds rate at 1.
    fit = bvarSvFit(data, p=2, lag1_prior_mean={ 0, 1, 1 }, quiet=1);

    struct svForecastControl fctl;
    fctl = svForecastControlCreate();
    // Five futures per kept draw and one 90% band
    fctl.n_paths = 5;
    fctl.level = 0.90;
    fc = bvarSvForecast(fit, 4, ctl=fctl);

The printout:

::

    ================================================================================
    BVAR-SV Density Forecast: 4 steps
    Futures: 10000 (2000 kept draws x 5)
    Point forecast: median of the futures
    ================================================================================
    Unstable draw fraction (kept draws with an explosive VAR): 0.1335

    gdp_growth
    Period        Median    90% lo    90% hi
    ----------------------------------------
    2020Q1         3.215     0.333     6.096
    2020Q2         2.964    -0.047     5.935
    2020Q3         2.989    -0.307     6.264
    2020Q4         2.988    -0.421     6.537

    inflation
    Period        Median    90% lo    90% hi
    ----------------------------------------
    2020Q1         2.300    -0.024     4.679
    2020Q2         2.245    -0.600     5.134
    2020Q3         2.157    -1.041     5.363
    2020Q4         2.115    -1.296     5.545

    fed_funds
    Period        Median    90% lo    90% hi
    ----------------------------------------
    2020Q1         1.491     0.692     2.255
    2020Q2         1.468     0.043     2.810
    2020Q3         1.481    -0.479     3.282
    2020Q4         1.494    -0.914     3.783
    ================================================================================

Remarks
-------

A keyword given to the forecast procedure together with *ctl* overrides that
field for the call; *ctl* itself is not changed.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`bvarSvForecast`, :func:`tvpSvForecast`

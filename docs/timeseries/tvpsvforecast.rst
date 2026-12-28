tvpSvForecast
=============

Purpose
-------
Simulate the predictive density of a time-varying-parameter VAR with stochastic volatility.

Format
------

.. function:: dfc = tvpSvForecast(result, h, n_paths={}, seed={}, level={}, parameter_drift={}, quiet=0, ctl={})

   :param result: A ``tvpSvResult`` from :func:`tvpSvFit`. A fit saved and loaded in a later session forecasts the same way because it stores the kept draws. To refit and score forecasts from several start dates, pass the fit to :func:`forecastEval`.
   :type result: struct

   :param h: Number of forecast steps, at least 1.
   :type h: scalar

   :param n_paths: Optional keyword, simulated paths per kept draw. Default = 1, so *result.n_kept* paths in all.
   :type n_paths: scalar

   :param seed: Optional keyword, seed of the simulation's random numbers. Default = 42. The same fit, settings and seed give the same forecast.
   :type seed: scalar

   :param level: Optional keyword, ascending central masses strictly between 0 and 1. Default = ``{ 0.68, 0.90 }``. The band for level L runs from the 100(1-L)/2 to the 100(1+L)/2 percentile of the paths. ``{}`` and ``""`` mean not given.
   :type level: scalar or vector

   :param parameter_drift: Optional keyword, 1 to step the coefficients, contemporaneous relations and log variances forward over the horizon by their random walks; 0 to hold each kept draw's last-fit-date values. Shocks are drawn in both cases. Default = 1.
   :type parameter_drift: scalar

   :param quiet: Optional keyword, 1 to suppress printing. Default = 0.
   :type quiet: scalar

   :param ctl: Optional keyword, an :class:`svForecastControl` from :func:`svForecastControlCreate`. A keyword given together with *ctl* overrides that field for this call; *ctl* itself is not changed. The horizon is always *h*; *ctl.h* is not read.
   :type ctl: struct

   *ctl* must be a ``svForecastControl`` structure or ``{}`` (omitted).
   Other values or structure types are refused.

   :return dfc: A :class:`densityForecastResult` containing:

       .. include:: include/densityforecastresult.rst

   :rtype dfc: struct

Examples
--------

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/us_macro_fred_qd.csv");
    data = loadd(fname, "date + gdp_growth + inflation + fed_funds");
    fit = tvpSvFit(data, p=2);
    fc = tvpSvForecast(fit, 8, n_paths=10);
    print fc.median;

Remarks
-------

For each kept draw and each of *n_paths* paths, the coefficients, the
contemporaneous relations and the log variances step forward from their
values at the last fit date by their random walks, with that draw's drift
covariances, and a shock is drawn at every horizon from the covariance
implied by that horizon's contemporaneous relations and log variances
(Cogley, Morozov and Sargent 2005). The paths are a sample from the
predictive density: the bands include future shocks, future parameter
drift and parameter uncertainty.

When the fit used *stable* = 1 and *parameter_drift* = 1, a
future coefficient path that is explosive at any horizon is redrawn as a
whole, as the fit truncates its coefficient paths to stable values
(Cogley, Morozov and Sargent 2005).
*dfc.explosive_redraw_rate* reports the share of paths redrawn. Because the
whole path to *h* must be stable, a longer *h* changes the earlier horizons
slightly. For a fit at the default *stable* = 0
nothing is redrawn and *dfc.explosive_redraw_rate* is 0.

**Paths that are left out.** A path is left out at every horizon for one of two
reasons: its coefficients are still explosive after 1,000 proposals, or one of
its values becomes infinite. *dfc.n_dropped_draws* counts both together, a warning
is printed for each reason, and *dfc.n_draws* counts the paths used.

**Dates.** *dfc.forecast_dates* continues the dates of the fit. It is empty when
the fit has no dates, fewer than three dates, or dates
that are not evenly spaced by day, week, month, quarter or year.

**Printed report.** The report shows the median and the first band of each
variable. Every requested band is in *dfc.bands*.

*dfc.median* is the point forecast. *dfc.mean* is empty: with parameter
drift the predictive density has no mean, because the future log variance
has heavy tails and so do the shocks it scales; with *parameter_drift* = 0
it is not returned either. Compare forecasts by their
medians. CRPS and log scores computed from *dfc.draws* are sample scores:
with parameter drift the CRPS of the predictive density is infinite, so
compare models only on equal numbers of paths. Pass the :func:`tvpSvFit`
result to :func:`forecastEval` to refit the model at each start date and
score the predictive medians. For forecasts you have already made, supply
the medians with *forecasts=*.

*dfc.log_vol_mean* and *dfc.log_vol_median* summarize the simulated log
variances (log of the structural shock variance) at each horizon.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`tvpSvFit`, :func:`irfCompute`, :func:`svForecastControlCreate`, :func:`bvarSvForecast`

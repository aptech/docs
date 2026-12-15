scenarioCompare
===============

Purpose
-------
Compare two scenario forecasts on the same fitted model: each scenario's forecast, the model's own forecast, and the difference between the scenarios with bands.

Format
------

.. function:: sc = scenarioCompare(fit, baseline, alternative, names={}, variable={}, units="", label="Scenario comparison", level={0.68, 0.90}, n_draws={}, seed=42, quiet=0, xreg_future={})

   :param fit: result from :func:`bvarFit` (posterior draws), :func:`varFit` (coefficients fixed at their least-squares estimates) or :func:`vecmToVar` (the VECM's coefficients fixed; refused when the VECM was fit with seasonal dummies or your own regressors). For a :func:`vecmToVar` result the forecast without conditions is the VECM's point forecast.
   :type fit: struct

   :param baseline: path of the first scenario: a finite entry fixes that variable at that step, a missing value leaves it free, as for :func:`condForecast`. :func:`scenarioPath` builds one by variable name.
   :type baseline: hxm matrix

   :param alternative: path of the second scenario, the same size as *baseline*.
   :type alternative: hxm matrix

   :param names: Optional keyword, the two scenario names. Default = "Baseline" $| "Alternative".
   :type names: 2x1 string array

   :param variable: Optional keyword, the variables to print, by name or number. Default = all. Every variable is in the result either way.
   :type variable: string, string array or vector

   :param units: Optional keyword, units shown in the printed titles.
   :type units: string

   :param label: Optional keyword, title of the printed tables. Default = "Scenario comparison".
   :type label: string

   :param level: Optional keyword, central mass of each band. Default = ``{ 0.68, 0.90 }``.

       Bayesian results show 68% and 90% bands; classical forecasts show 95%; use ``level=`` for any other.
       scenarioCompare defaults to 68% and 90% bands for every fit, classical fits included.

   :type level: scalar or vector

   :param n_draws: Optional keyword, as for :func:`condForecast`: for a :func:`bvarFit` result, the number of posterior draws to use, at most *fit.n_kept*.
   :type n_draws: scalar

   :param seed: Optional keyword, seed for the simulated shocks. Default = 42.
   :type seed: scalar

   :param quiet: Optional keyword, set to 1 to suppress printed output. Default = 0.
   :type quiet: scalar

   :param xreg_future: Optional keyword, future values of the user's exogenous regressors, excluding the generated VAR trend. Required when the model was fit with *xreg*.
   :type xreg_future: hxK matrix

   :return sc: An instance of a :class:`scenarioComparison` structure containing:

       .. include:: include/scenariocomparison.rst

   :rtype sc: struct

Examples
--------

Hold the Funds Rate or Cut It
+++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    // Seven quarterly US series, 1960Q1-2019Q4; the last is the funds rate
    data = loadd(
        getGAUSSHome("pkgs/timeseries/examples/data/fred_qd_medium_dated.csv")
    );
    fit = bvarFit(data, p=3, n_draws=2000, quiet=1);

    hold = scenarioPath(fit, 8, "ffr", 1.64);
    cut = scenarioPath(fit, 8, "ffr", 1.64 - ({ 0.25, 0.5, 0.75, 1, 1, 1, 1, 1 }));

    sc = scenarioCompare(
        fit,
        hold,
        cut,
        names="Hold" $| "Cut",
        variable="defl" $| "gdp",
        label="Cut minus hold"
    );

For each variable named, the printout shows the model's own forecast with no
assumed path, each scenario's median, and the difference (cut minus hold)
with its 68% band.

Classical VAR
+++++++++++++

::

    struct varResult fit_var;
    fit_var = varFit(data, p=3, trend=1, resid_cov="df", quiet=1);
    hold_var = scenarioPath(fit_var, 8, "ffr", 1.64);
    cut_var = scenarioPath(fit_var, 8, "ffr", 0.64);
    sc_var = scenarioCompare(fit_var, hold_var, cut_var);

Remarks
-------

**VAR fits.** Conditional paths use *fit.sigma*, the covariance selected
by :func:`varFit`'s *resid_cov*. Coefficients remain fixed. A fitted trend
continues automatically at T + 1, T + 2, ..., and *xreg_future* holds only
the user's regressors. A :func:`vecmToVar` result uses the VECM's fixed
levels VAR coefficients and covariance in both scenarios.

**Pairing.** Both scenarios are run on the same fit, so they use the same
posterior draws in the same order. For each draw the difference is taken
between the two expected paths (the scenario effects of
:func:`condForecast`), so the bands describe uncertainty about the
coefficients and the error covariance, not simulated shocks. With fixed
coefficients (:func:`varFit`) the difference has no uncertainty, every band
equals it, and the printout says so. Medians and bands use type-7 quantiles
(linear between order statistics), as elsewhere in the library.

**What a scenario answers.** Every future shock may move to deliver an
assumed path, so each scenario is the forecast the model expects when the
conditioned variables follow that path, not the effect of deciding the path.
See :func:`condForecast`.

**Shocks behind each scenario.** Read *shock_median* and *shock_bands* from
*baseline* and *alternative*. These summarize signed recursive structural
shocks in the fit's variable order. Each shock has unit variance before
conditioning under each draw's covariance. A one-unit shock moves its own
variable on impact by the corresponding diagonal entry of that draw's lower
Cholesky factor. This is the innovation standard deviation given the
variables ordered before it. Reordering the variables changes the shocks.
The nested *shock_draws* fields are empty.

**No path.** The model's own forecast comes from :func:`bvarForecast` (the
median of simulated paths, from the same posterior draws and seed, with its
own simulated shocks) for a :func:`bvarFit` result, and from
:func:`varForecast` (the point forecast) for a :func:`varFit` result.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`scenarioPath`, :func:`condForecast`, :func:`bvarForecast`

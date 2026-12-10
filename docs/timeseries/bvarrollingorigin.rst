bvarRollingOrigin
=================

.. warning::

   ``bvarRollingOrigin`` is retired. Use :func:`forecastEval` with
   :func:`forecastModel` for current forecast evaluation. Select prior
   settings using only the initial training sample, as shown in the
   :func:`bvarPriorSelect` forecast comparison. Those settings are held
   during evaluation; the prior search is not repeated at every origin.

The following is a historical reference for older programs, not the current
forecast-evaluation API.

Historical purpose
------------------
Evaluate Bayesian VAR forecasts out of sample: refit at a series of forecast origins and score the forecasts of the following periods, for several prior tightness values at once.

Format
------

.. function:: ev = bvarRollingOrigin(y, tightness, model_names, reestimation_policy, truth_vintage, p={}, const=1, initial_window=0, h=1, step=1, n_draws=5000, posterior_seed_base=120260723, origin_seed_stride=1000003, forecast_seed_offset=500000, energy_draw_stride=5, lag_decay=1, lag1_prior_mean=1, sigma_prior_df={}, intercept_vc=1e7, residual_variances="ar_p", residual_variances_values={}, pit_bins=10, overall_tightness={}, choose_by="map")

   :param y: the data, oldest row first. A single date column in a dataframe is used as the time index and left out of the model.
   :type y: TxM matrix or dataframe

   :param tightness: overall tightness of each fixed-tightness model. May be empty when ``overall_tightness=bvarChoose()`` adds a chosen model.
   :type tightness: vector

   :param model_names: one label per value in *tightness*, plus one for the chosen model when ``overall_tightness=bvarChoose()`` adds one.
   :type model_names: string array

   :param reestimation_policy: "expanding" (each origin's training window starts at the first row) or "rolling" (a window of *initial_window* rows that moves with the origin).
   :type reestimation_policy: string

   :param truth_vintage: a label for the data the forecasts are scored against (for example the database vintage), kept in the result.
   :type truth_vintage: string

   :param p: Required keyword, lag order. There is no default.
   :type p: scalar

   :param const: Optional keyword, 1 to include a constant, 0 to omit it. Must be a scalar 0 or 1. Default = 1.
   :type const: scalar

   :param initial_window: Optional keyword, number of rows in the first training window; the first forecast starts at row *initial_window* + 1. Required in practice: the default 0 is refused.
   :type initial_window: scalar

   :param h: Optional keyword, forecast horizon. Default = 1. The last origin leaves *h* rows to score.
   :type h: scalar

   :param step: Optional keyword, rows between forecast origins. Default = 1.
   :type step: scalar

   :param n_draws: Optional keyword, simulated paths per model and origin. Default = 5000.
   :type n_draws: scalar

   :param posterior_seed_base: Optional keyword, seed of the first origin's posterior draws; origin *k* uses *posterior_seed_base* + (*k* - 1) x *origin_seed_stride*. Every model at an origin uses the same seeds. Default = 120260723.
   :type posterior_seed_base: scalar

   :param origin_seed_stride: Optional keyword, increment between origin seeds. Default = 1000003.
   :type origin_seed_stride: scalar

   :param forecast_seed_offset: Optional keyword, offset from an origin's posterior seed to its forecast seed. Default = 500000.
   :type forecast_seed_offset: scalar

   :param energy_draw_stride: Optional keyword, stride for subsampling paths when computing the energy score. Default = 5.
   :type energy_draw_stride: scalar

   :param lag_decay: Optional keyword, Minnesota lag decay, held in every model; it cannot be chosen here. Default = 1.
   :type lag_decay: scalar

   :param lag1_prior_mean: Optional keyword, numeric prior mean of each variable's own first-lag coefficient: one value for all variables or one per variable, each in [0,1]. Use 1 for persistent levels and rates, 0 for growth rates. Default = 1. The search holds these means fixed.
   :type lag1_prior_mean: scalar or Mx1 vector

   :param sigma_prior_df: Optional keyword, prior degrees of freedom of the residual covariance. Default = ``{}``, which resolves to *m* + 2. An explicit value must exceed *m* + 1.
   :type sigma_prior_df: scalar

   :param intercept_vc: Optional keyword, prior variance of the constants. Default = 1e7.
   :type intercept_vc: scalar


   :param residual_variances: Optional keyword, ``"ar_p"`` (default: each series' AR(p) with a constant on the full training sample) or ``"ar_1"`` (drop the first *p* rows, then fit AR(1) with a constant, as in GLP 2015). ``bvarChoose()`` or ``bvarChoose("ar_1")`` marks the variances for search. The search starts from the method values unless explicit values override them.
   :type residual_variances: string or struct

   :param residual_variances_values: Optional keyword, a positive vector with one variance per series. These values override the method. ``bvarChoose(v)`` marks the variances for search starting at *v*. Default = empty.
   :type residual_variances_values: Mx1 or 1xM vector, or struct

   :param pit_bins: Optional keyword, number of bins of the probability integral transform histograms. Default = 10.
   :type pit_bins: scalar

   :param overall_tightness: Optional keyword, ``bvarChoose(x)`` adds one model, after the fixed ones, whose overall tightness is chosen again on each origin's training window, as :func:`bvarPriorSelect` chooses it, starting at *x* (``bvarChoose()`` starts at 0.2). Left out (the default), only the fixed tightness values are evaluated. Fixed values go in *tightness*, not here.
   :type overall_tightness: struct

   :param choose_by: Optional keyword, used only when a model is chosen. ``"map"`` (default): log marginal likelihood plus the priors of Giannone, Lenza and Primiceri (2015) on what is chosen (a Gamma prior on the tightness, mode 0.2, standard deviation 0.4; an inverse-gamma prior on each chosen residual variance, with its peak near 0.02 squared, which suits data in logs multiplied by four and rates in decimals; see the Remarks of :func:`bvarPriorSelect`), :func:`bvarPriorSelect`'s default. ``"ml"``: log marginal likelihood alone.
   :type choose_by: string

   :return ev: An instance of a :class:`bvarRollingResult` structure. The main members:

       .. list-table::
          :widths: auto

          * - ev.n_origins
            - Scalar, number of forecast origins.

          * - ev.origin_rows
            - n_origins x 1, the row at which each forecast starts.

          * - ev.origin_dates
            - n_origins x 1, the date at which each forecast starts; empty if *y* had no date column.

          * - ev.model_names
            - The model labels, fixed models first.

          * - ev.model_tightness
            - n_models x 1, each model's tightness; missing for the chosen model.

          * - ev.chosen_tightness
            - n_origins x 1, the tightness chosen at each origin; empty when no model is chosen.

          * - ev.choose
            - String array, what the chosen model searched at each origin: ``"overall_tightness"``, or that and ``"residual_variances"`` (2x1); ``""`` when no model is chosen.

          * - ev.choose_by
            - String, ``"map"`` or ``"ml"``, in lower case; used only when a model is chosen.

          * - ev.prior_residual_variances
            - n_origins x M, the residual variances *residual_variances* gives on each training window. Fixed-tightness models and a model that chooses only its tightness use them; a model that chooses its residual variances starts from them. The energy score of every model is standardized by them.

          * - ev.energy_score
            - (n_origins x h) x n_models, the energy score of each forecast (a score of the joint forecast of all variables; lower is better), with each variable divided by the square root of its value in *ev.prior_residual_variances*.

          * - ev.status
            - n_origins x (1 + n_models), 0 where the cell succeeded; the first column is the least-squares VAR. A search that does not converge, or in which the tightness or a residual variance stops at the edge of its range (where :func:`bvarPriorSelect` reports *status* "at_bound"), is a fit failure (1), and its *chosen_tightness* entry is missing.

          * - ev.mean_crps
            - h x (n_models x m), the continuous ranked probability score averaged over origins; lower is better. Columns: model, then variable.

          * - ev.rmse
            - h x (n_models x m), root mean squared error of the forecast mean.

          * - ev.mean_log_score_loss
            - h x (n_models x m), average negative log predictive density.

          * - ev.ols_rmse
            - h x m, root mean squared error of the least-squares VAR forecast.

          * - ev.crps, ev.forecast_mean, ev.forecast_median, ev.actual
            - (n_origins x h) x ..., the same quantities origin by origin (rows: origin, then horizon).

          * - ev.ols_error, ev.mean_error, ev.median_error
            - Actual minus the least-squares forecast, the predictive mean or the predictive median, respectively.

          * - ev.level, ev.bands
            - *ev.level* is 0.68 | 0.90. *ev.bands* is an array of two :class:`band` structures, the 68% and 90% central intervals, origin by origin: *ev.bands[i].lower* and *ev.bands[i].upper* are (n_origins x h) x (n_models x m), columns model, then variable.

          * - ev.summary_available
            - Scalar, 1 if every cell succeeded; the averages are missing otherwise, and *ev.summary_reason* says why.

   :rtype ev: struct

Examples
--------

Fixed Tightness Against the Marginal-Likelihood Choice
++++++++++++++++++++++++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    // Quarterly US data, 1960Q1-2019Q4: the date and six growth rates
    // (growth rates take the prior center lag1_prior_mean = 0)
    data = loadd(
        getGAUSSHome("pkgs/timeseries/examples/data/fred_qd_medium_dated.csv")
    );
    y = data[., "date" "gdp" "cons" "inv" "defl" "wage" "hours"];

    // A forecast every fourth quarter from 2000Q1, eight quarters ahead
    string names = { "fixed 0.2", "tight 0.05", "chosen" };
    ev = bvarRollingOrigin(
        y,
        { 0.2, 0.05 },
        names,
        "expanding",
        "FRED-QD 2026-02",
        p=2,
        initial_window=160,
        h=8,
        step=4,
        n_draws=1000,
        overall_tightness=bvarChoose(),
        lag1_prior_mean=0
    );

    print "Forecast origins:" ev.n_origins;
    print "Chosen tightness, first and last origin:" ev.chosen_tightness[1 ev.n_origins]';

    // CRPS of inflation (variable 4 of 6), one and eight quarters ahead,
    // by model (columns: model, then variable)
    print ev.mean_crps[1 8, 4 10 16];

The full comparison, with a guide, is the workflow
``examples/workflows/bvar_shrinkage_choice.e``.

Remarks
-------

At each origin every model is fitted on the training rows only: the prior's
residual scales, the posterior and, for the chosen model, the tightness are
all recomputed from those rows. Forecasts that start at consecutive origins
overlap, so the scores of different origins are not independent.

The chosen model at an origin is exactly the model with its tightness fixed
at the chosen value: the same prior, the same seeds, the same scores. With
``residual_variances=bvarChoose()`` as well it is the model with
its tightness fixed at the chosen value and the chosen residual variances
supplied, with the same forecasts and scores except the energy score (see
below). The chosen variances are not returned: *ev.prior_residual_variances*
holds the values *residual_variances* gives on each training window,
which are where that model's search starts. To see the variances chosen at
an origin, call :func:`bvarPriorSelect` on that origin's training rows. The
energy score is standardized by the values in *ev.prior_residual_variances*
for every model, so that all models are scored on one scale. Whether choosing the residual variances improves forecasts differs
from one system to the next, and a tightness chosen together with the
residual variances cannot be compared with one chosen with fixed ones: run the
evaluation once with each setting and compare the scores, as in the last
example of :func:`bvarPriorSelect`.

Library
-------
timeseries

Source
------
var.src

.. seealso:: Functions :func:`bvarChoose`, :func:`bvarPriorSelect`, :func:`bvarFit`, :func:`bvarForecast`

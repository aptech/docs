.. list-table::
   :widths: auto

   * - ctl.h
     - Scalar, stored forecast horizon. Default = 12. Pass the horizon as *h* to the forecast procedure.

   * - ctl.mode
     - String, forecast mode. Default = ``""`` (empty). :func:`bvarSvForecast` resolves it to ``"simulate"`` and also accepts ``"mean_path"``; an explicit *mode* keyword overrides this field. :func:`tvpSvForecast` always simulates and accepts ``""`` or ``"simulate"``.

   * - ctl.n_paths
     - Scalar, simulation paths per posterior draw (per kept draw for :func:`tvpSvForecast`). Default = 100. :func:`bvarSvForecast` uses it in ``"simulate"`` mode. Without *ctl=*, :func:`tvpSvForecast` uses 1.

   * - ctl.level
     - Vector, ascending central masses of the credible bands. Default = ``{ 0.68, 0.90 }``. :func:`bvarSvForecast` supports 0.68, 0.90, or both; :func:`tvpSvForecast` takes any levels strictly between 0 and 1. The headline interval uses *level[1]*.

   * - ctl.store_draws
     - Scalar, 1 to store simulated forecast paths in *dfc.draws*, 0 to discard them. Default = 0. Used by :func:`bvarSvForecast` in ``"simulate"`` mode; :func:`tvpSvForecast` does not read it and always returns its paths.

   * - ctl.seed
     - Scalar, random seed for simulation. Default = 42.

   * - ctl.parameter_drift
     - Scalar, :func:`tvpSvForecast` only: 1 steps the coefficients, contemporaneous relations and log variances forward over the horizon; 0 holds each draw's last-fit-date values and still draws shocks. Default = 1. :func:`bvarSvForecast` refuses 0.

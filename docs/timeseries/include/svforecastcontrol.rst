.. list-table::
   :widths: auto

   * - ctl.h
     - Scalar. Default = 12. Not read: the horizon is always the *h* argument of the forecast procedure.

   * - ctl.n_paths
     - Scalar, simulated futures per kept draw. Default = 1.

   * - ctl.seed
     - Scalar, random seed of the simulation. Default = 42.

   * - ctl.level
     - Scalar or ascending vector, central masses of the credible bands, each strictly between 0 and 1. Default = ``{ 0.68, 0.90 }``.

   * - ctl.parameter_drift
     - Scalar, :func:`tvpSvForecast` only: 1 steps the coefficients, contemporaneous relations and log variances forward over the horizon; 0 holds each draw's last-fit-date values and still draws shocks. Default = 1. :func:`bvarSvForecast` refuses 0.

.. list-table::
   :widths: auto

   * - result.model
     - String, selected ETS model label (for example ``"ANN"``, ``"AAdA"``, or ``"MAdM"``).

   * - result.alpha
     - Scalar, level smoothing parameter.

   * - result.beta
     - Scalar, trend smoothing parameter. 0 if no trend component.

   * - result.gamma
     - Scalar, seasonal smoothing parameter. 0 if no seasonal component.

   * - result.phi
     - Scalar, damping parameter. 0 if the trend is not damped.

   * - result.init_level
     - Scalar, estimated initial level.

   * - result.init_trend
     - Scalar, estimated initial trend. 0 if no trend component.

   * - result.init_season
     - px1 vector, initial seasonal states. Empty matrix if non-seasonal.

   * - result.sigma2
     - Scalar, maximum-likelihood innovation variance, SSE / *result.n_obs*. With a
       multiplicative error the errors are relative, so it is not in the
       units of the data.

   * - result.sigma2_bc
     - Scalar, innovation variance allowing for the estimated parameters,
       SSE / (*result.n_obs* - *result.n_params*). A missing value when
       *result.n_obs* is not larger than *result.n_params*. :func:`etsFit`, :func:`autoEts`
       and :func:`etsResults` print it as Sigma^2 (df-adj.), and
       :func:`etsForecast` uses it for the prediction intervals.

   * - result.log_likelihood
     - Scalar, maximized log-likelihood with the innovation variance
       concentrated out, :math:`-\tfrac{n}{2}\ln \mathrm{SSE} - \sum_t \ln|\hat{y}_t|`, where *n* = *result.n_obs*.
       SSE is the sum of the squared residuals (relative errors for a
       multiplicative-error model), and the sum over the one-step fitted
       values :math:`\hat{y}_t` appears only for multiplicative error. It
       leaves out terms that do not depend on the parameters: the full Gaussian
       log-likelihood at :math:`\sigma^2 = \mathrm{SSE}/n` is this value plus
       :math:`\tfrac{n}{2}(\ln n - \ln 2\pi - 1)`. +INF for an exact fit, with all
       residuals 0. A missing value for the result :func:`autoEts` returns on
       a constant series.

   * - result.aic
     - Scalar, Akaike information criterion. -INF for an exact fit; a missing
       value when *result.log_likelihood* is missing.

   * - result.aicc
     - Scalar, corrected Akaike information criterion. A missing value when
       *result.log_likelihood* is missing. Otherwise +INF when *result.n_obs* is at most
       *result.n_params* + 2, and -INF for an exact fit to a longer series.

   * - result.bic
     - Scalar, Bayesian information criterion (Schwarz). -INF for an exact
       fit; a missing value when *result.log_likelihood* is missing.

   * - result.residuals
     - Nx1 vector, in-sample residuals.

   * - result.fitted
     - Nx1 vector, in-sample fitted values.

   * - result.converged
     - Scalar, 1 if the optimizer converged, 0 otherwise. When the second
       search of :func:`autoEts` gives a better fit, 1 if either search of
       that model converged. A value of 1 means that the search stopped
       normally; it does not mean that no other parameter values fit better,
       because a likelihood can have more than one peak.

   * - result.n_params
     - Scalar, number of estimated parameters in the fitted model: the
       smoothing parameters and the initial states. 0 for the result
       :func:`autoEts` returns on a constant series, which estimates nothing.

   * - result.error_type
     - Scalar, encoded error type: 0 = additive, 1 = multiplicative.

   * - result.trend_type
     - Scalar, encoded trend type: 0 = none, 1 = additive, 2 = damped.

   * - result.season_type
     - Scalar, encoded seasonal type: 0 = none, 1 = additive, 2 = multiplicative.

   * - result.period
     - Scalar, seasonal period used during fitting.

   * - result.n_obs
     - Scalar, number of observations used in fitting. etsFit refuses missing values, so this is the length of the input series.

   * - result.y
     - Nx1 vector, original series stored for use by :func:`etsForecast`.

   * - result.dates
     - Nx1 vector of dates when *y* was supplied with a date column. Empty
       otherwise.

   * - result.freq
     - String, frequency of *result.dates*: ``"annual"``, ``"quarterly"``,
       ``"monthly"``, ``"weekly"`` or ``"daily"``. Empty when *y* has no dates.

   * - result.series_name
     - String, column name of the fitted series. Empty if it has none.

   * - result.status
     - Scalar, 0 when a model was fitted and the optimizer converged, 2 when
       a model was fitted but the optimizer did not converge
       (*result.converged* is 0). Any other value means that no model was
       fitted; it can be seen only with ``ctl.on_error = "return"``, because
       the default is to stop with the message.

       === ==============================================================
       1   *y* is too short for the model (:func:`etsFit`).
       2   The optimizer did not converge; the estimates are returned.
       3   No model was found for the requested error type (:func:`autoEts`).
       4   *y* has a zero or negative value, and a named model has a
           multiplicative error or season (:func:`etsFit`) or the search
           is limited to ``ctl.error`` = 1.
       5   Internal error.
       6   *y* has a missing or infinite value.
       7   *y* has more than one series or is a string or category
           column, or a setting is outside its allowed values.
       === ==============================================================

   * - result.status_message
     - String, the reason no model was fitted, or the warning when
       *result.status* is 2. Empty when *result.status* is 0.

   * - result.warning_message
     - String, empty or the warning that *y* has too few observations to
       compare models (:func:`autoEts`, and :func:`etsFit` with no model
       given). Set under both ``ctl.on_error`` values; printed only under
       ``ctl.on_error = "stop"``. It does not change *result.status*.

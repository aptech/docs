.. list-table::
   :widths: auto

   * - result.fit_settings
     - :class:`bvarSvControl` structure, the settings the fit used, with the keywords applied. Pass it as *ctl* to repeat the fit.

   * - result.m
     - Scalar, number of endogenous variables.

   * - result.p
     - Scalar, lag order.

   * - result.n_obs
     - Scalar, number of fitted observations (T - p).

   * - result.n_total
     - Scalar, number of rows of *y* (T).

   * - result.const
     - Scalar, 1 if a constant was included.

   * - result.var_names
     - mx1 string array, variable names.

   * - result.prior
     - String, ``"minnesota"``.

   * - result.residual_variances
     - String, how the residual variances of the prior were found: ``"ar_p"``, ``"ar_1"`` or ``"values"``.

   * - result.residual_variances_values
     - mx1 vector, the residual variances the prior used.

   * - result.has_ssvs
     - Scalar, 1 if SSVS was on.

   * - result.level
     - Vector, the central masses of every *_bands* field, in ascending order.

   * - result.b_mean
     - Kxm matrix, posterior mean of the coefficients over all sweeps after burn-in. One column per equation. Rows: constant (when fitted), lag 1 of every variable, ..., lag p of every variable, then the exogenous regressors.

   * - result.b_median
     - Kxm matrix, posterior median of the coefficients over the kept draws.

   * - result.b_sd
     - Kxm matrix, posterior standard deviation of the coefficients over all sweeps after burn-in.

   * - result.b_bands
     - Array of :class:`band` structures, one per level: ``result.b_bands[i].lower`` and ``result.b_bands[i].upper`` are the equal-tailed quantiles of the kept draws at ``result.b_bands[i].level``. Kxm matrices.

   * - result.sv_mu_mean, result.sv_mu_median, result.sv_mu_sd, result.sv_mu_bands
     - Level of each shock's log variance, mx1: mean, median, standard deviation and bands. Element i belongs to shock i; see Remarks for the order.

   * - result.sv_phi_mean, result.sv_phi_median, result.sv_phi_sd, result.sv_phi_bands
     - Persistence of each shock's log variance, in the same form.

   * - result.sv_sigma2_mean, result.sv_sigma2_median, result.sv_sigma2_sd, result.sv_sigma2_bands
     - Innovation variance of each shock's log variance, in the same form.

   * - result.pip_b
     - Kxm matrix, SSVS only: for each lag coefficient, the share of kept draws in which it was in the slab. The constant and the exogenous regressors have 1.

   * - result.pip_u
     - (m(m-1)/2)x1 vector, SSVS only: the same share for the entries of L below the diagonal, row by row: [2,1], [3,1], [3,2], ...

   * - result.phi_accept_rate
     - mx1 vector, Metropolis-Hastings acceptance rate of each shock's persistence draw after burn-in.

   * - result.y
     - Txm matrix, the data without the date column.

   * - result.xreg
     - Exogenous regressors, one row per row of *y*. Empty if none.

   * - result.dates
     - Tx1 POSIX dates of *y*. Empty if *y* has no date column.

   * - result.fit_dates
     - (T-p)x1 POSIX dates of the fitted rows, p+1 to T. Empty if *y* has no date column.

   * - result.fitted
     - (T-p)xm matrix, fitted values at *b_mean*.

   * - result.residuals
     - (T-p)xm matrix, residuals at *b_mean*.

   * - result.shock_sd_mean, result.shock_sd_median, result.shock_sd_bands
     - Standard deviation of each structural shock by date, (T-p)xm, one row per fitted date: mean over all sweeps after burn-in, median and bands over the kept draws.

   * - result.resid_sd_mean, result.resid_sd_median, result.resid_sd_bands
     - Standard deviation of each variable's residual by date, in the same form.

   * - result.unstable_draw_fraction
     - Scalar, share of kept draws whose VAR has a root on or outside the unit circle. These draws are kept.

   * - result.n_draws
     - Scalar, number of sweeps after burn-in.

   * - result.n_burn
     - Scalar, number of burn-in sweeps.

   * - result.keep_every
     - Scalar, one draw was kept out of this many sweeps.

   * - result.n_kept
     - Scalar, number of kept draws.

   * - result.seed
     - Scalar, random seed used.

   * - result.b_draws
     - (n_kept K)xm matrix, kept draws of the coefficients. Draw d is rows (d-1)K+1 to dK, in the layout of *b_mean*.

   * - result.alpha_draws
     - n_kept x m(m-1)/2 matrix, kept draws of the entries of -L below the diagonal, row by row: [2,1], [3,1], [3,2], ... One row per draw.

   * - result.sv_mu_draws, result.sv_phi_draws, result.sv_sigma2_draws
     - n_kept x m matrices, kept draws of the volatility parameters.

   * - result.h_last_draws
     - n_kept x m matrix, kept draws of each shock's log variance at the last fitted date.

   * - result.shock_sd_draws, result.resid_sd_draws
     - (n_kept (T-p))xm matrices, kept draws of the shock and residual standard deviations by date. Draw d is rows (d-1)(T-p)+1 to d(T-p).

   * - result.pip_b_draws, result.pip_u_draws
     - SSVS only: the kept draws of the inclusion indicators, 0 or 1. *pip_b_draws* has the layout of *b_draws*, with 1 for the constant and the exogenous regressors; *pip_u_draws* has the layout of *alpha_draws*. Empty without SSVS.

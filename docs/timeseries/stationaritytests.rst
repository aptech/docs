stationarityTests
=================

Purpose
-------
Print the ADF and KPSS results and an optional Phillips-Perron (PP) result in one table. Each row states the conclusion at the 5% level.

Format
------

.. function:: stationarityTests(y)
              stationarityTests(y, trend="ct", pp=1)

   :param y: the series. A dataframe with one numeric column and an optional date column is also accepted; the column name labels the output.
   :type y: Nx1 vector or dataframe

   :param trend: Optional keyword, deterministic terms in the test regressions: ``"c"`` (constant) or ``"ct"`` (constant and linear trend). Accepted in any letter case; other values give an error. Default = ``"c"``.
   :type trend: string

   :param pp: Optional keyword, 1 to add the Phillips-Perron test. Default = 0.
   :type pp: scalar

Examples
--------

Test annual Nile flow first with a constant, then with a constant and
linear trend. The second call also includes PP.

::

    new;
    library timeseries;

    nile = loadd(getGAUSSHome("pkgs/timeseries/examples/data/nile.csv"));
    stationarityTests(nile);

    // Allow a linear trend and include Phillips-Perron.
    stationarityTests(nile, trend="ct", pp=1);

GAUSS prints the following tables.

::

    Stationarity tests: Flow (constant, 100 observations)
    ================================================================================
    Test  Statistic  p-value  5% critical  Conclusion at 5%
    ----------------------------------------------------------
    ADF      -4.049    0.001       -2.892  Reject unit root
    KPSS      0.869    <0.01        0.463  Reject stationarity

    Stationarity tests: Flow (constant + trend, 100 observations)
    ================================================================================
    Test  Statistic  p-value  5% critical  Conclusion at 5%
    ----------------------------------------------------------------
    ADF      -4.791   <0.001       -3.456  Reject unit root
    KPSS      0.238    <0.01        0.146  Reject trend stationarity
    PP       -6.690   <0.001       -3.456  Reject unit root

Remarks
-------

Read each conclusion against the hypothesis for that row.

- ADF and PP test the hypothesis that the series has a unit root.
- With ``trend="c"``, KPSS tests stationarity around a constant mean.
  With ``trend="ct"``, KPSS tests stationarity around a linear trend.

The significance level is fixed at 5%. The conclusions use unrounded
values and follow the same rules as the individual tests.

- ADF and PP reject a unit root only when the ADF or PP Z(t) statistic
  is below its finite-sample 5% critical value. Equality gives
  non-rejection. The asymptotic p-value can suggest a different
  conclusion near 5%.
- KPSS rejects stationarity when its p-value is below 0.05. A value
  displayed as 0.050 can fall on either side of 0.05 before rounding.

**Cannot reject** means the evidence is insufficient to reject the
hypothesis. It does not establish that the hypothesis is true.

For Nile flow, ADF rejects a unit root and KPSS rejects stationarity
around a constant. Allowing a linear trend still leads KPSS to reject
trend stationarity. The drop in flow around 1899 could reflect a shift
in the mean. These results alone cannot identify the cause or determine
whether to difference the series. One way to investigate is to compare
forecasts from a model with a shift in the mean and a model for annual
changes over the same years, using only the data available at each date.

The ADF lag length is chosen by AIC, as in :func:`adfTest`. For *n* input
levels, the search runs from zero through
:math:`\min(\lceil12(n/100)^{1/4}\rceil,\lfloor n/2\rfloor-d-1)`, with
*d* = 1 for ``"c"`` and 2 for ``"ct"``. Candidates use the same
*n* - *max_lags* - 1 observations; the selected regression is refit on
*n* - *lags* - 1 observations. ADF p-values are asymptotic MacKinnon (1994)
approximations; critical values use MacKinnon (2010) at that final sample size.

KPSS uses the Newey-West (1994) data-driven bandwidth with Bartlett weights
and all *n* observations, as in :func:`kpssTest` with ``lags={}``.
Its pilot lag is :math:`q=\lfloor n^{2/9}\rfloor`; using detrended residual
autocovariances :math:`\gamma_j` divided by *n*, set
:math:`s_0=\gamma_0+2\sum_{j=1}^q\gamma_j` and
:math:`s_1=2\sum_{j=1}^q j\gamma_j`. The bandwidth is
:math:`\min(n-1,\lfloor1.1447((s_1/s_0)^2)^{1/3}n^{1/3}\rfloor)`.
This differs from the short rule used by the KPSS check inside
:func:`autoArima`. KPSS critical values are asymptotic values from
Kwiatkowski et al. (1992), Table 1; p-values are interpolated from that table,
with values outside it shown as ``<0.01`` or ``>0.10``.

When included, PP uses *m* = *n* - 1 regression observations and bandwidth
:math:`\max(1,\lfloor4(m/100)^{2/9}\rfloor)`, as in :func:`ppTest` with
``lags={}``. The table reports its Z(t) statistic and asymptotic p-value.

Trend values are accepted in any letter case. Invalid trends, missing or
nonfinite data, constant series, or degenerate test regressions give an
error; missing rows are not silently removed.

The function prints only. Use :func:`adfTest`, :func:`kpssTest` and
:func:`ppTest` for the individual results.

Library
-------
timeseries

Source
------
tests.src

.. seealso:: Functions :func:`tsDisplay`, :func:`adfTest`, :func:`kpssTest`, :func:`ppTest`

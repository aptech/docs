plotVarInputs
=============

Purpose
-------
Inspect the observed series before fitting a model. Each panel shows one
variable on its own scale, in the order of the input columns.

Format
------

.. function:: plotVarInputs(y)
              plotVarInputs(y, y_label=units, heading="Danish money demand")
              plotVarInputs(y, dates=dates, freq="quarterly", forecast=1, output_dir=".")

   :param y: N observations of K numeric series, with an optional date column.
       Use at least two rows. The series must have finite values and no missing observations.
   :type y: NxK matrix or dataframe

   :param y_label: Optional keyword. Supply one label for all panels or one
       per series in column order. The default leaves the vertical axes unlabeled.
   :type y_label: string or Kx1 string array

   :param dates: Optional keyword. Supply the observation dates here when
       *y* has no date column. Use one source of dates. The dates must run
       in chronological order on a regular calendar without gaps.
   :type dates: Nx1 date vector

   :param freq: Optional keyword. The choices are "annual", "quarterly",
       "monthly", "weekly" and "daily". The default infers the frequency
       from at least three dates. With two dates, supply the frequency.
   :type freq: string

   :param heading: Optional keyword. Each title starts with this text,
       followed by the series name. Default = "Observed model inputs".
   :type heading: string

   :param output_dir: Optional keyword. Save the figure as *inputs.png* in
       this folder, replacing any file of that name. By default the figure
       opens without saving a file.
   :type output_dir: string

   :param forecast: Optional keyword. Set to 1 to mark the last observation
       and label its period. The figure still shows only observations.
       Default = 0.
   :type forecast: scalar

Examples
--------

Inspect the units of four Danish series
+++++++++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/vecm_family_denmark_dated.csv");
    y = loadd(fname, "date + LRM + LRY + IBO + IDE");
    string units = { "log real money", "log real income",
        "bond rate, fraction", "deposit rate, fraction" };

    plotVarInputs(y, y_label=units, heading="Danish money demand");

The first two panels show log levels. The last two show interest rates
as fractions. The labels leave the values unchanged.

Mark the last observation and save a figure
+++++++++++++++++++++++++++++++++++++++++++

::

    new;
    library timeseries;

    fname = getGAUSSHome("pkgs/timeseries/examples/data/vecm_family_denmark_dated.csv");
    y = loadd(fname, "date + IBO + IDE");

    plotVarInputs(y[., "IBO" "IDE"], dates=y[., "date"], freq="quarterly",
        y_label="fraction", forecast=1, output_dir=".");

Both panels end at 1987Q3. The call saves *inputs.png* in the current
folder. To show a forecast and its intervals, use :func:`plotForecast`.

Library
-------
timeseries

Source
------
forecast_compare.src

.. seealso:: Functions :func:`varFit`, :func:`bvarFit`, :func:`vecmFit`, :func:`plotForecast`

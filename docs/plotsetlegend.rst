
plotSetLegend
==============================================

Purpose
----------------

Adds a legend to a graph, or one legend for all the graphs on the canvas.

Format
----------------
.. function:: plotSetLegend(&myPlot, label[, location[, orientation]][, scope=scope])
              plotSetLegend(&myPlot, turn_off)

    :param &myPlot: A :class:`plotControl` structure pointer.
    :type &myPlot: struct pointer

    :param label: names of the line labels.
    :type label: string array

    :param location: Optional argument, the location to place the legend.

        If a string, the location string may contain up to three tokens, or words.

        #.  Vertical location: ``"top"`` (default), ``"vcenter"`` or ``"bottom"``. (Note: for backwards compatibilty ``"middle"`` may still be used for ``"vcenter"``. However, new programs should use ``"vcenter"``).

        #.  Horizontal location: ``"left"``, ``"hcenter"`` or ``"right"`` (default). (Note: for backwards compatibility ``"center"`` may still be used for ``"hcenter"``. However, new programs should use ``"hcenter"``).

        #.  Inside/Outside location: ``"inside"`` (default), ``"bottom"`` or ``"outside"``.

        If a vector, *location* represents the coordinates on the graph where the top, left corner of the legend will be placed.

        With ``scope="canvas"``, one of ``"bottom"`` (default), ``"top"``, ``"left"`` or ``"right"``.

    :type location: string or 2x1 vector

    :param orientation: Optional argument, 0 for a horizontal legend or 1 for a vertical legend.
    :type orientation: scalar

    :param scope: Optional keyword input. ``"plot"`` (default) draws the legend with its graph. ``"canvas"`` adds the labels to one legend for all the graphs on the canvas that use ``"canvas"``.
    :type scope: string

    :param turn_off: ``"off"`` will disable the legend.
    :type turn_off: string

Technical Notes
---------------

-  The *location* parameter is a string with up to three tokens or words that are separated by a space. For example,

   ::

       location = "top right";
       location = "right top";
       location = "inside top right";

-  Use :func:`plotSetLegendFont` to control the legend font family, size and color.
-  Use :func:`plotSetLegendBkd` to control the legend background color and opacity.
-  Use :func:`plotSetLegendBorder` to control the legend border color and thickness.
-  See :func:`plotSetTextInterpreter`, for instructions on using LaTeX, or HTML in the legend labels.

Examples
----------------

Example 1: A legend for one graph
+++++++++++++++++++++++++++++++++

::

    // Declare plotControl structure
    struct plotControl myPlot;

    // Initialize plotControl structure
    myPlot = plotGetDefaults("scatter");

    // Set labels, location, and orientation of legend
    label = "sample A"$|"sample B";
    location = "top right";
    orientation = 0;
    plotSetLegend(&myPlot, label, location, orientation);

    // Create data
    x = rndn(30, 2);
    y = rndn(30, 2);

    // Plot the data with the legend settings
    plotScatter(myplot, x, y);

Example 2: One legend for a grid of graphs
++++++++++++++++++++++++++++++++++++++++++

::

    // Declare plotControl structure and fill in default values
    struct plotControl myPlot;
    myPlot = plotGetDefaults("xy");

    // One legend, below all of the graphs
    plotSetLegend(&myPlot, "sine"$|"cosine", "bottom", scope="canvas");

    x = seqa(0, 0.1, 63);

    // Use the same 'myPlot' for every graph
    for i(1, 4, 1);
        plotLayout(2, 2, i);
        plotXY(myPlot, x, sin(i * x)~cos(i * x));
    endfor;

    // The next graph should fill the canvas
    plotClearLayout();

Remarks
-------

**One legend for the canvas**

With ``scope="canvas"`` the graphs share one legend. It is centered on its side of
the canvas, outside of all the graphs, and the graphs become a little smaller to
make room for it. At the top, it is below the title from :func:`plotCanvasTitle`.

-  Use one :class:`plotControl` structure for all of the graphs, as in Example 2. The
   last graph drawn sets the font, border, background and orientation of the legend.
-  Every labeled line, bar or symbol gets an entry. An entry with the same label and
   the same look (color, line style and symbol) as another is shown once. If one label
   is used with two colors, it is shown twice. Line thickness does not count: legends
   draw thick and thin lines alike.
-  A graph joins the legend only if its own :class:`plotControl` structure says
   ``scope="canvas"``. Other graphs keep their own legends.
-  The legend stays on its side until a graph is drawn with another *location*. If two
   graphs give a location, the last one is used.
-  The entries are side by side at the top and bottom, and stacked at the left and
   right, unless you set *orientation*. Entries that do not fit in one row or column
   continue in the next. A legend that would take more than a third of the canvas is
   drawn smaller.
-  :func:`plotAddXY` and the other `plotAdd` functions add entries. They do not move the
   legend or change how it looks.
-  Drawing again in one cell of a layout replaces the entries of that graph. A new graph
   that fills the whole canvas removes the legend.
-  *scope* stays in the :class:`plotControl` structure. Use ``scope="plot"`` to give a
   graph its own legend again.

.. include:: include/plotattrremark.rst

.. seealso:: Functions :func:`plotSetLegendFont`, :func:`plotSetTextInterpreter`, :func:`plotSetLegendBkd`, :func:`plotSetLegendBorder`, :func:`plotLayout`, :func:`plotCanvasTitle`

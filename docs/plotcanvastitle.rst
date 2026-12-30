
plotCanvasTitle
==============================================

Purpose
----------------

Adds one title above all the graphs on the canvas.

Format
----------------
.. function:: plotCanvasTitle(text[, font_name[, font_size[, font_color]]])

    :param text: the title. This may contain HTML for the creation of Greek letters, mathematical symbols and text formatting. An empty string, ``""``, removes the title.
    :type text: string

    :param font_name: Optional keyword input, font or font family name. The default is the font of a graph title.
    :type font_name: string

    :param font_size: Optional keyword input, font size in points. The default is a little larger than a graph title.
    :type font_size: scalar

    :param font_color: Optional keyword input, named color or RGB value. The default is the color of a graph title.
    :type font_color: string

Examples
----------------

Example 1: A title for a grid of graphs
+++++++++++++++++++++++++++++++++++++++

::

    // Create data
    x = seqa(0, 0.1, 63);

    // Draw two graphs, side by side
    plotLayout(1, 2, 1);
    plotXY(x, sin(x), title="Sine");

    plotLayout(1, 2, 2);
    plotXY(x, cos(x), title="Cosine");

    // Add one title above both graphs
    plotCanvasTitle("Trigonometric functions");

    // The next graph should fill the canvas
    plotClearLayout();

Example 2: Set the font
+++++++++++++++++++++++

Continuing with the graphs from the previous example:

::

    // Replace the title and set its size and color
    plotCanvasTitle("Sine and cosine", font_size=20, font_color="firebrick");

    // Remove the title. The graphs take its room back
    plotCanvasTitle("");

Remarks
-------

Call :func:`plotCanvasTitle` after you have drawn the graphs. It acts on the
current graph tab, the one that :func:`plotSave` would save. If there is no
graph yet, it is an error.

The graphs become a little lower to make room for the title, so the title never
covers a graph. A long title continues on a new line. A title that
would take more than a third of the canvas is drawn smaller. A LaTeX title stays
on one line. The positions and sizes that
:func:`plotLayout` and :func:`plotCustomLayout` set are then parts of the room
that is left below the title.

A canvas has one title. A second call replaces it. Drawing again in one cell of a
layout keeps the title. A new graph that fills the whole canvas removes it.

The title is centered on the canvas. The text is read in the same way as graph
titles are by default: as HTML, plain text or LaTeX, as set for the graph title in
**Tools > Preferences > Graphics**.

To set the title of a single graph, use :func:`plotSetTitle`.

.. seealso:: Functions :func:`plotLayout`, :func:`plotCustomLayout`, :func:`plotSetTitle`, :func:`plotCanvasSize`, :func:`plotSave`

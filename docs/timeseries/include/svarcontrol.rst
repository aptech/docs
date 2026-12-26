.. list-table::
   :widths: auto

   * - ctl.narrative_restr
     - Reserved. Leave empty in this release.

   * - ctl.zero_weights
     - String, prior for zero restrictions. ``"irf"`` (default) puts the prior on impulse responses. ``"structural"`` puts it on structural coefficients, as in the figures of Arias, Rubio-Ramirez and Waggoner (2018). With structural weights, results can change when a variable is rescaled.

   * - ctl.algorithm
     - Scalar. Select 0 for automatic choice (default), 1 for random rotations with accept-reject or 2 for column-by-column construction that satisfies zero restrictions exactly. The automatic choice uses 2 when there are zero restrictions and 1 otherwise.

.. note:: A control declared with ``struct svarControl ctl;`` has an empty *zero_weights* field. :func:`irfCompute` treats it as ``"irf"`` and leaves the control unchanged. If you saved a control before *zero_weights* was added, check the return code from ``loadStruct`` before using it. The old control cannot be loaded into the new structure. ``loadStruct`` returns 1 and an empty control. Passing that control to :func:`irfCompute` would use the default settings. Create a new control with :func:`svarControlCreate` and reapply your settings.

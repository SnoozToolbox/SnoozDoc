.. _module_foundationmodelexport:

Foundation Model Export
=======================

**Module name:** ``FoundationModelExport``

**Package:** CEAMSModules 7.6.0

**Version:** 0.0.0

Overview
--------

Writes the file of one recording for a foundation model, and updates the files of the cohort in the output folder. The model of this version is SleepFM-1 (``sleepfm1``). The module expects the channels at the rate of the model and standardized, as :ref:`module_resample` (``linear``) and :ref:`module_rescalesignal` give them.

* One HDF5 file per recording, ``<study ID>.hdf5``, with one dataset per channel at the top level of the file (each channel of the recording, named after it), float16, in chunks of one window of 5 minutes, compressed with gzip. The channels are cut to their common part. A ``/`` in a name is written ``-``.
* The written file is checked with the loading rules of the model. A file that does not pass is deleted.
* ``channel_groups.json`` lists the channel names of the exported files by modality. ``export_log.tsv`` has one row per recording, and ``export_exclusions.tsv`` one row per recording or channel left out, with its reason code.
* A recording without a channel for a modality, or shorter than one window, is not exported.
* A recording exported again replaces its file and its rows. A recording excluded at a new run has its earlier file removed.

The files and the reason codes are described in :ref:`ExportPSGForFoundationModels`.

Inputs
------

.. list-table::
   :widths: 18 20 12 50
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - Input
     - Format
     - Default
     - Description
   * - ``filename``
     - str
     - —
     - The PSG file of the recording. Its name gives the study ID.
   * - ``signals``
     - list of SignalModel
     - —
     - The channels to write, at the rate of the model and standardized.
   * - ``checks``
     - pandas.DataFrame
     - —
     - The checks of ChannelChecks (the problems of the recording and of its channels).
   * - ``mapping``
     - pandas.DataFrame
     - —
     - The mapping of ApplyChannelMapping (the modality of each channel, the channels left out).
   * - ``output_folder``
     - str
     - —
     - The folder of the files of the cohort.
   * - ``target_model``
     - str
     - empty
     - The name of the target model. Empty, SleepFM-1.

Outputs
-------

.. list-table::
   :widths: 18 20 62
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - Output
     - Format
     - Description
   * - ``report``
     - pandas.DataFrame
     - The row of the recording in ``export_log.tsv``.

Usage in a process
------------------

1. Open **Dev Tools -> New process** in Snooz.
2. In the Module Library, find **Foundation Model Export** under the **Files I/O** category.
3. Drag the module onto the process canvas.
4. Connect the required inputs from upstream modules (or set values in the **Settings** tab).
5. Connect outputs to downstream modules as needed.
6. Double-click the module to configure parameters in the **Settings** tab.
7. Run the process and inspect results in the **Results** tab.

.. note::

   For general guidance on building processes with modules, see :doc:`/dev_guide/explore_ex`.

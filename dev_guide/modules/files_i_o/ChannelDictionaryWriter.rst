.. _module_channeldictionarywriter:

Channel Dictionary Writer
=========================

**Module name:** ``ChannelDictionaryWriter``

**Package:** CEAMSModules 7.6.0

**Version:** 0.0.0

Overview
--------

Writes the channel dictionary with the new names, and the report of the recordings, for the tool :ref:`MapChannelsToModalities`. The module runs once for the cohort. The tool reads the channel names on its pages, so the module reads no signal.

* ``channel_dictionary.json`` keeps the names of the dictionary it started from, then adds the new names, each under the modality chosen by the user. A name is never changed, and each name is written once.
* ``channel_mapping_report.tsv`` has one row per recording, with the columns File, Folder, Montage, one column per modality (its channels), "Not used" and "Without" (the modalities without a channel).
* The files with the same names in the output folder are replaced.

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
   * - ``recordings``
     - dict
     - —
     - ``{path: {"montage": str, "channels": [names]}}``, the selected channels of each recording.
   * - ``dictionary_file``
     - str
     - empty
     - The channel dictionary the new names are added to (JSON ``{modality: [names]}``). Empty, the dictionary of SleepFM.
   * - ``choices``
     - dict
     - —
     - ``{name: modality}``, the new names, each with its modality, ``""`` for a name not used.
   * - ``output_folder``
     - str
     - —
     - The folder of ``channel_dictionary.json`` and ``channel_mapping_report.tsv``.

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
   * - ``dictionary_file``
     - str
     - The path of the new channel dictionary.

Usage in a process
------------------

1. Open **Dev Tools -> New process** in Snooz.
2. In the Module Library, find **Channel Dictionary Writer** under the **Files I/O** category.
3. Drag the module onto the process canvas.
4. Connect the required inputs from upstream modules (or set values in the **Settings** tab).
5. Connect outputs to downstream modules as needed.
6. Double-click the module to configure parameters in the **Settings** tab.
7. Run the process and inspect results in the **Results** tab.

.. note::

   For general guidance on building processes with modules, see :doc:`/dev_guide/explore_ex`.

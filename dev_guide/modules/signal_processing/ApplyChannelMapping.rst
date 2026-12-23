.. _module_applychannelmapping:

Apply Channel Mapping
=====================

**Module name:** ``ApplyChannelMapping``

**Package:** CEAMSModules 7.6.0

**Version:** 0.0.0

Overview
--------

Keeps the channels of a recording whose names are in the channel dictionary, under their own names, with the modality of the dictionary. The channel dictionary is a JSON file ``{modality: [names]}``, in the format of ``channel_groups.json`` of SleepFM.

* A channel is found by its exact name. Another spelling is another name.
* A channel excluded by :ref:`module_channelchecks` is not used.
* A channel marked as corrupted in the annotations (``art_snooz_channel`` of Detect EEG Artifacts, ``art_inspector`` ``art_channel`` of Inspect EEG channels) is not used when the user unticked it. A channel used although marked gets a warning.
* A modality without a channel gives the problem ``MISSING_MODALITY_<modality>`` of the recording.

The settings view lists, for the files of the tool, the channel names that are not in the dictionary, the recordings without a modality and the channels marked as corrupted, with a check box to leave each one out. The tool :ref:`ExportPSGForFoundationModels` shows it in its step "Manage Channels".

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
     - The recording, for the choices of the user and the messages.
   * - ``signals``
     - list of SignalModel
     - —
     - One signal per channel (ChannelChecks merges the sections of a discontinuous recording).
   * - ``checks``
     - pandas.DataFrame
     - empty
     - The checks of ChannelChecks. A channel it excluded is not used. Empty, every channel is used.
   * - ``dictionary_file``
     - str
     - empty
     - The channel dictionary. Empty, the dictionary of SleepFM.
   * - ``corrupted_channels``
     - dict
     - empty
     - ``{recording: {channel: {"use": bool, "reason": str}}}``, the channels marked as corrupted and the choice of the user (the settings view). Empty, no channel is left out.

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
   * - ``signals``
     - list of SignalModel
     - The signals of the channels used, unchanged.
   * - ``mapping``
     - pandas.DataFrame
     - One row per channel of the recording (level ``channel``) with its modality, its status, its sample rate and its reason codes (``NOT_MAPPED`` for a name not in the dictionary, ``ARTIFACT_HIGH`` for a corrupted channel). One row per modality (level ``modality``), covered or missing.

Usage in a process
------------------

1. Open **Dev Tools -> New process** in Snooz.
2. In the Module Library, find **Apply Channel Mapping** under the **Signal Processing** category.
3. Drag the module onto the process canvas.
4. Connect the required inputs from upstream modules (or set values in the **Settings** tab).
5. Connect outputs to downstream modules as needed.
6. Double-click the module to configure parameters in the **Settings** tab.
7. Run the process and inspect results in the **Results** tab.

.. note::

   For general guidance on building processes with modules, see :doc:`/dev_guide/explore_ex`.

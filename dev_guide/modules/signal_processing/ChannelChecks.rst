.. _module_channelchecks:

Channel Checks
==============

**Module name:** ``ChannelChecks``

**Package:** CEAMSModules 7.6.0

**Version:** 0.0.0

Overview
--------

Checks the channels of a recording before they are used, and repairs what can be repaired. Every channel is kept in the output, the excluded ones too. The table ``checks`` tells which ones to use.

* The decisions of the artifact detections come first. A channel with an exclusion marker (the event ``art_snooz_channel`` that Detect EEG Artifacts writes over a channel it excludes) is excluded.
* A discontinuous recording has several sections. A gap of up to 30 s between two sections is filled by linear interpolation. After a longer gap, only the longest part of the recording is kept.
* A run of missing values (NaN, Inf) of up to 1 s is filled by linear interpolation. A longer run excludes the channel.
* The flat parts and the clipping are checked only on the channels that no artifact detection analysed (no event of its groups on the channel), such as the ECG, the EMG or the breathing, and only when their values change continuously. The SpO2, the heart rate, the position or the light change by steps, so they are not checked.
* A sample rate that is not a whole number gives an information.
* For an EDF file, the header is checked (unit, inverted physical range, duplicate labels).

The module is used by the tool :ref:`ExportPSGForFoundationModels`, where the step "Manage Channels" sets the shares above which a flat or clipped channel is excluded. The tool gives no exclusion marker. The channels excluded by Detect EEG Artifacts are listed in "Corrupted channels" of the step, where the user chooses to export them or not.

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
     - The recording. Its header is read when it is an EDF file.
   * - ``signals``
     - list of SignalModel
     - —
     - The channels, as read by PSGReader (several sections per channel for a discontinuous recording).
   * - ``events``
     - pandas.DataFrame
     - —
     - The events of the recording, for the exclusion markers and the events of the artifact detections.
   * - ``parameters``
     - dict or its text
     - empty
     - | The settings of the checks. Empty gives the defaults.
       | flat_window_s (30.0), the windows of the flat check, in seconds.
       | flat_relative_sd (0.01), a window is flat under this share of the SD of the active windows.
       | flat_warn_above (0.05) and flat_exclude_above (0.5), the shares of flat windows for a warning and an exclusion.
       | clip_warn_above (0.01) and clip_exclude_above (0.2), the shares of clipped samples for a warning and an exclusion.
       | nan_gap_limit_s (1.0), the longest run of missing values filled, in seconds.
       | gap_fill_limit_s (30.0), the longest gap between two sections filled, in seconds.
       | exclusion_markers (art_snooz_channel), the event groups that exclude a channel.
       | analysed_groups (art_snooz*, art_noise, art_muscle, art_60Hz, SpO2), the event groups of the artifact detections.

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
     - One signal per channel, the sections merged, the short gaps and the short runs of missing values filled. After a longer gap, only the longest part of the recording.
   * - ``checks``
     - pandas.DataFrame
     - One row per channel (level ``channel``) with its status (``usable``, ``warning`` or ``excluded``), its reason codes, its message and its measures (flat and clipped shares, missing values, SD, unit...). One row per problem of the file (level ``file``). The reason codes are FLATLINE, CLIPPING, NAN_RUN, DISCONTINUOUS, NONINTEGER_FS, ARTIFACT_HIGH, INVERTED_RANGE and DUPLICATE_LABEL.

Usage in a process
------------------

1. Open **Dev Tools -> New process** in Snooz.
2. In the Module Library, find **Channel Checks** under the **Signal Processing** category.
3. Drag the module onto the process canvas.
4. Connect the required inputs from upstream modules (or set values in the **Settings** tab).
5. Connect outputs to downstream modules as needed.
6. Double-click the module to configure parameters in the **Settings** tab.
7. Run the process and inspect results in the **Results** tab.

.. note::

   For general guidance on building processes with modules, see :doc:`/dev_guide/explore_ex`.

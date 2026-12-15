.. _module_artifactdetails_events_analysis:

Artifact Details
================

**Module name:** ``ArtifactDetails``

**Package:** CEAMSModules 7.6.0

**Version:** 0.0.0

Overview
--------

Compute artifact characteristics from filtered EEG and export reports. 

Inputs
------

Event DataFrames use the columns ``group``, ``name``, ``start_sec``,
``duration_sec`` and ``channels``. Start times are measured from the beginning
of the recording, and durations are in seconds.

.. list-table::
   :widths: 25 20 15 50
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - Input
     - Format
     - Default
     - Description
   * - ``recording_path``
     - str
     - —
     - Recording path. Required when exporting individual artifact characteristics.
   * - ``subject_info``
     - dict
     - —
     - Recording metadata containing ``filename`` (without path or extension), ``id1`` and ``id2``.
   * - ``signals``
     - list[SignalModel]
     - —
     - Filtered EEG before artifact masking. Each signal supplies samples, ``sample_rate``, ``channel`` and ``start_time``. Segments for the same channel must have the same sampling rate and cover each event without gaps, overlaps or non-finite samples.
   * - ``artifact_events``
     - Pandas DataFrame
     - —
     - Detected artifacts to characterize, each associated with one channel. Events outside the selected EEG channels are ignored. The group/name pair ``art_snooz_channel`` is reserved for channel exclusions.
   * - ``stages_cycles``
     - Pandas DataFrame
     - —
     - Sleep stages (group ``stage``; names 0, 1, 2, 3, 4, 5 and 9) and cycles (group and name ``cycle``).
   * - ``detection_periods``
     - Pandas DataFrame
     - —
     - Periods selected for artifact detection. Their intersection with scored stages and signal coverage defines the analyzed time before excluded events are subtracted.
   * - ``events``
     - Pandas DataFrame
     - —
     - Existing recording events, including annotations used to exclude time or identify previously excluded channels.
   * - ``excluded_groups``
     - str or None
     - —
     - Comma-separated groups selecting previously excluded events. If names are also supplied, groups and names form corresponding pairs and must have the same length; otherwise all matching groups are selected.
   * - ``excluded_names``
     - str or None
     - —
     - Comma-separated names selecting previously excluded events. If groups are also supplied, names and groups form corresponding pairs; otherwise all matching names are selected. Empty groups and names select no exclusions. Exclusions apply to the matching channel.
   * - ``report_constants``
     - dict or str
     - —
     - Dictionary or Python literal containing positive integers ``N_CYCLES`` and ``N_HOURS``. These limit the detailed cycle and clock-hour columns, not the overall totals.
   * - ``sleep_cycle_param``
     - dict or str
     - —
     - Sleep cycle delimiter parameters as a dictionary or Python literal, included in the cohort report.
   * - ``artifact_parameters``
     - dict or str
     - —
     - Artifact detector and selection parameters as a dictionary or Python literal, included in the cohort report.
   * - ``cohort_filename``
     - str
     - —
     - Path to the cohort TSV file. An empty value disables this export. An existing file must have the same columns as the new report.
   * - ``export_artifacts``
     - bool or str
     - —
     - Export one TSV of individual artifact characteristics per recording. String values ``"True"`` and ``"False"`` are also accepted. If both exports are disabled, detections pass through without analysis.
   * - ``channel_exclusion``
     - dict or str
     - None
     - Dictionary or Python literal with ``enabled`` (bool), ``threshold`` (0–100), ``stages`` (list of stage labels) and ``cycles`` (comma-separated positive cycle numbers). When enabled, a cohort report is required. Empty cycles use only stage totals; cycle numbers cannot exceed ``N_CYCLES``.

Outputs
-------

.. list-table::
   :widths: 15 20 65
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - Output
     - Format
     - Description
   * - ``filtered_artifact_events``
     - Pandas DataFrame
     - Individual detections retained for writing, including annotations to preserve on channels outside the analysis.
   * - ``channel_exclusion_events``
     - Pandas DataFrame
     - Full-channel exclusion annotations, including existing annotations that must be preserved when replacing them.
   * - ``events_to_remove``
     - list[tuple]
     - ``(group, name)`` pairs no longer present after filtering, for PSGWriter.

The cohort TSV contains one row per selected EEG channel, with analyzed and
artifact durations and percentages by stage, cycle and clock hour, plus
event-level summary measures. ``channel_excluded`` reports the current
automatic decision, not prior annotations, and is blank when disabled or
unavailable. Overlapping artifact time is counted once in duration and
percentage statistics.

Individual artifact TSV files contain one row per artifact segment and
channel, including duration, peak-to-peak amplitude, RMS amplitude and RMS
multiplied by duration. Each exported TSV has a companion ``_info.tsv`` file
describing its columns.

Usage in a process
------------------

1. Open **Dev Tools -> New process** in Snooz.
2. In the Module Library, find **Artifact Details** under the **Events Utilities** category.
3. Drag the module onto the process canvas.
4. Connect the required inputs from upstream modules (or set values in the **Settings** tab).
5. Connect outputs to downstream modules as needed.
6. Double-click the module to configure parameters in the **Settings** tab.
7. Run the process and inspect results in the **Results** tab.

.. note::

   For general guidance on building processes with modules, see :doc:`/dev_guide/explore_ex`.

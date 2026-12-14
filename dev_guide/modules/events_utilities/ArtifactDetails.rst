.. _module_artifactdetails:

Artifact Details
================

**Module name:** ``ArtifactDetails``

**Package:** CEAMSModules 7.6.0

**Version:** 0.0.0

Overview
--------

Computes the characteristics of the artifacts on the filtered EEG and exports a cohort report, and optionally one file of artifacts per recording.

Inputs
------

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
     - string
     - —
     - The recording path. Required when ``export_artifacts`` is True.
   * - ``subject_info``
     - dict
     - —
     - | filename : Recording filename without path and extension.
       | id1 : Identification 1
       | id2 : Identification 2
   * - ``signals``
     - a list of SignalModel
     - —
     - | The filtered EEG, before the artifacts are masked.
       | Each item of the list is a SignalModel object as described below:
       | signal.samples : The actual signal data as numpy list
       | signal.sample_rate : the sampling rate of the signal
       | signal.channel : current channel label
       | signal.start_time : The start time of the signal in sec
       | (for more info : look into common/SignalModel)
       | The segments of a channel must have the same sampling rate and cover each artifact without gaps, overlaps or non-finite samples.
   * - ``artifact_events``
     - Pandas DataFrame
     - —
     - | Artifact events defined as (columns=['group', 'name','start_sec','duration_sec','channels'])
       | Each artifact has exactly one channel. Artifacts on channels that are not in ``signals`` are ignored.
   * - ``stages_cycles``
     - Pandas DataFrame
     - —
     - | Sleep stages and cycles defined as (columns=['group', 'name','start_sec','duration_sec','channels'])
       | The sleep stage group has to be commons.sleep_stage_group (stage) and
       | the sleep cycle group has to be commons.sleep_cycle_group (cycle)
   * - ``detection_periods``
     - Pandas DataFrame
     - —
     - | Periods selected for the artifact detection (columns=['group', 'name','start_sec','duration_sec','channels'])
       | The analyzed time is their overlap with the scored stages and the signals, minus the excluded events.
   * - ``events``
     - Pandas DataFrame
     - —
     - All the events of the recording, used to find the excluded events.
   * - ``excluded_groups``
     - String
     - —
     - | Comma-separated groups of the events excluded before the detection.
       | With ``excluded_names``, each group goes with the name at the same position, so both lists must have the same length.
       | Alone, it selects all the events of these groups. An exclusion applies to its own channel.
   * - ``excluded_names``
     - String
     - —
     - | Comma-separated names of the events excluded before the detection.
       | Alone, it selects all the events with these names.
   * - ``report_constants``
     - dict
     - {'N_CYCLES': 6, 'N_HOURS': 9}
     - Constants used in the report (N_CYCLES, N_HOURS), positive integers. They limit the columns per cycle and per clock hour, not the totals.
   * - ``sleep_cycle_param``
     - Dict
     - —
     - Options used to define the cycles, copied into the cohort report (same format as in :ref:`Spindles Details <module_spindlesdetails>`).
   * - ``artifact_parameters``
     - Dict
     - {}
     - Options of the artifact detectors and of the selection, copied into the cohort report.
   * - ``cohort_filename``
     - String
     - —
     - | Path and filename of the cohort report (TSV). Empty, no cohort report is written.
       | An existing file must have the same columns as the new report.
   * - ``export_artifacts``
     - bool
     - False
     - True : generate a file per subject of the characteristics of each artifact.

At least one of ``cohort_filename`` and ``export_artifacts`` must be set.

Outputs
-------

This module has no outputs. It writes its results to TSV files.

- The cohort report (``cohort_filename``) has one row per selected EEG channel, with the analyzed and artifact durations and percentages per stage, cycle and clock hour, and the mean characteristics of the artifacts. Overlapping artifact time is counted once.
- With ``export_artifacts``, one file per recording (``<recording>_artifacts.tsv``) has one row per artifact and channel, with the duration, the peak-to-peak amplitude, the RMS amplitude and the RMS amplitude times the duration. It is saved in an ``artifacts_characteristics`` folder next to the cohort report, or next to the recording when there is no cohort report.
- Each file has a companion ``_info.tsv`` file that describes its columns.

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

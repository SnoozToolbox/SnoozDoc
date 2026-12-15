.. _artifact_cohort_info:

EEG artifact cohort report
==========================

This dictionary describes the columns in an EEG artifact cohort report.
The columns in a report depend on its selected hours and cycles; consult the
``_info.tsv`` file generated with the report for its exact columns.

In brief, the dictionary covers:

* **Identifiers** for recording and channel.
* **General settings** for cycle, sleep-stage, and filter.
* **Artifact detector**: settings, thresholds, and event labels.
* **Analyzed and artifact time** by sleep stage, cycle, and clock hour.
* **Detected artifact event statistics**: 
   - mean duration
   - mean peak-to-peak
   - mean RMS amplitude
   - summed RMS amplitude-duration
* **Channel exclusion status**.



:download:`Download the dictionary snooz_1_2_0_EEG_artifact_cohort_report_info.tsv <https://f004.backblazeb2.com/file/snooz-release/doc/snooz_1_2_0_EEG_artifact_cohort_report_info.tsv>`

.. csv-table:: EEG artifact cohort report
   :file: snooz_1_2_0_EEG_artifact_cohort_report_info.tsv
   :delim: tab
   :header-rows: 1
   :widths: 30 70
   :align: left
   :class: left-align-caption wrap-table

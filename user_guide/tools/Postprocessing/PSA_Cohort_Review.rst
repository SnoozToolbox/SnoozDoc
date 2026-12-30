.. _PSA_Cohort_Review:

=================================================
Review EEG Spectral Power for the cohort
=================================================

What it does and what you get
-----------------------------

A tool to explore, clean (such as removing bad channels or renaming channels), and transpose the EEG spectral power report in order to have 1 subject per row.

The tool gives, from one file name (see `Results`_)

* the clean report (``_clean`` added to the file name), with the selected channels only and their edited labels, in the same format as the input reports;
* the transposed report (``_transposed`` added to the file name), with one subject per row and the selected channels (ROIs included) and frequency bands as additional columns.

Before you start
----------------

The EEG spectral power report is written by the :ref:`Power_Spectral_Analysis` tool in Snooz, with one row per recording, channel and frequency bin.

.. note::

   Run :ref:`Power_Spectral_Analysis` with the distributions you need checked in its step "Output Files" ("Total", "Distribution per hour", "Distribution per sleep cycle"). This tool exports only the distributions found in the report.

.. _PSA_Cohort_Review_run:

Run it step by step
-------------------

The example reviews the report ``E:/NSRR/psa_cohort.tsv`` written by :ref:`Power_Spectral_Analysis` for the channels ``EEG`` and ``EEG(sec)`` of the two NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf`` (see :ref:`Power_Spectral_Analysis_run`, 1 Hz frequency bins from 0 to 30 Hz). It exports the clean and the transposed reports of three frequency bands, for the "Total" activity.

**1. "Input Files"**

*EEG spectral power reports*

Add the EEG spectral power reports written by the :ref:`Power_Spectral_Analysis` tool with "Add reports". You can add more than one report.
Each recording of the reports is a subject of "Subjects". "Clear" removes all the reports.

*Channel labels*

Double-click a channel label to edit it. You can edit it at the subject level, in "Channels of the subject", or at the cohort level, in "Channels of the cohort". A label edited at the cohort level changes for all the subjects loaded.
Uncheck a channel to remove it.

*Regions of interest*

You can add a region of interest (ROI) at the cohort level to average several channels together. Click "Add ROI", then check the channels to include in the ROI (the list holds the channels of the cohort loaded).
Check "blank" to leave the ROI empty when data are missing for the mean. Otherwise the missing data are ignored.
The ROI is named ``ROI_`` followed by its channel labels, with ``_b`` at the end when "blank" is checked (for example, ``ROI_C3C4`` for the channels C3 and C4).

.. warning::

   Rename your channel labels first. Adding the ROIs must be the final step.

"Report information" gives the number of subjects and of channel labels of the reports.

In the example, add ``E:/NSRR/psa_cohort.tsv`` and keep the two channels.

.. image:: ./PSA_Cohort_Review/psacr_input_files.png
   :width: 600
   :alt: The step Input Files with the subjects learn-nsrr01 and learn-nsrr02 and the channels EEG and EEG(sec) checked
   :align: center

**2. "Frequency Band"**

"Frequency bins available [low, high[" lists the frequency bins of the reports. Define the bands in "Frequency bands to compute".

You can add a new band with the button "Add" or load an existing file with the button "Load". You can edit the bands loaded (double-click a cell). The values must be within the frequency bins available, so add the reports in step 1 first.
"Remove" removes the selected band. "Save" saves the bands you edited in a .tsv file, which "Load" can read later.

The spectral power can be absolute or relative.

- For absolute power, fill only the numerator of the band, "num-start(Hz)" and "num-end(Hz)". Leave "den-start(Hz)" and "den-end(Hz)" as nan (not a number).
- For relative power, fill the numerator and the denominator of the band. The relative power is the power of the numerator band divided by the power of the denominator band, in percent. For example, 1-4 Hz over 0.5-32 Hz gives the power from 1 to 4 Hz as a percentage of the power from 0.5 to 32 Hz.

In the example, add three bands, 1-4 Hz and 11-16 Hz for the absolute power, and 1-4 Hz over 1-30 Hz for the relative power.

.. image:: ./PSA_Cohort_Review/psacr_bands.png
   :width: 600
   :alt: The step Frequency Band with the 1 Hz bins of the report and the bands 1-4 Hz, 11-16 Hz and 1-4 Hz over 1-30 Hz
   :align: center

**3. "Output File"**

Check the reports you want to generate.

   * the clean report, with the selected channels only and their edited labels, in the same format as the input reports ("Export the clean EEG spectral report");
   * the transposed report, with one subject per row and the selected channels (ROIs included) and frequency bands as additional columns ("Export the transposed EEG spectral report", checked by default).

To export the transposed report, choose the activity variables in "Activity variables", that is how to average the spectral power across the recording:

    * **Total** to output the average through the whole recording (default).
    * **Distribution per clock hour** to output the average per real clock hour, from hour 1 to 9 by default.
    * **Distribution per hour spent in each sleep stage** to output the average per stage when it reaches an hour, from hour 1 to 9 by default.
    * **Distribution per sleep cycle** to output the average per sleep cycle, from sleep cycle 1 to 6 by default.

Only the choices found in the report are listed. For a report of the analysis per annotation, the averages are given for each annotation, and **Distribution per hour spent in each sleep stage** is not available.

The maximum number of hours and sleep cycles, and the starting point (either the first sleep stage or the sleep onset) are defined when running the :ref:`Power_Spectral_Analysis` tool.

Define the filename to save the exported files in "Filename" (click "Choose"). The suffix _clean or _transposed is added to the filename, and the files are .tsv (tab separated values) files. For example, ``cohort.tsv`` gives ``cohort_clean.tsv`` and ``cohort_transposed.tsv``.

.. Warning::

   The output files are replaced if they already exist.

Then click "Run".

In the example, check both reports, keep "Total" and choose ``E:/NSRR/psa_review.tsv``.

.. image:: ./PSA_Cohort_Review/psacr_output.png
   :width: 600
   :alt: The step Output File with both reports checked, the activity variables Total and the file E:/NSRR/psa_review.tsv
   :align: center

Results
-------

In the example, the run took a few seconds. It wrote ``E:/NSRR/psa_review_clean.tsv`` (120 rows, one per recording, channel and frequency bin, and 703 columns, as the input report) and ``E:/NSRR/psa_review_transposed.tsv`` (2 rows, one per subject, and 55 columns).

**The clean report**

The clean report has the same variable names as the input report. See :ref:`Power_Spectral_Analysis` for its columns.

**The transposed report**

In the transposed report, the channel label and the frequency band are added to the variable name as a suffix, with ``abs`` for the absolute power or ``rel`` for the relative power.

.. note::

   * ``total_act`` becomes ``total_act_abs_EEG F3-RC_1_4`` for the channel ``EEG F3-RC`` and the absolute power in the frequency band 1-4 Hz.
   * ``total_act`` becomes ``total_act_rel_EEG F3-RC_1_4`` for the channel ``EEG F3-RC`` and the relative power in the frequency band 1-4 Hz.

The first column is ``filename``. With "Total", each channel and band gives the total spectral power and the total spectral power in each sleep stage of the report (for example ``total_N2_act``, "Total - The total spectral power (uV^2) in N2." in the information file of the report). In the example, 2 channels, 3 bands and 9 activity variables (``total_act``, ``total_W_act``, ``total_N1_act``, ``total_N2_act``, ``total_N3_act``, ``total_N2N3_act``, ``total_NREM_act``, ``total_R_act``, ``total_Unscored_act``) give the 54 columns after ``filename``. Some of the N2 columns are as below.

.. list-table::
   :widths: 16 21 21 21 21
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - filename
     - total_N2_act_abs_EEG_1_4
     - total_N2_act_abs_EEG_11_16
     - total_N2_act_rel_EEG_1_4
     - total_N2_act_rel_EEG(sec)_1_4
   * - learn-nsrr01
     - 77.97
     - 5.71
     - 66.72
     - 68.78
   * - learn-nsrr02
     - 136.73
     - 17.28
     - 61.27
     - 64.13

Troubleshooting
---------------

**"Add a PSA file in the step '1-Input Files'"**

Add the reports in "Input Files" before clicking "Run".

**"Select at least one export in the step '3-Output File'"**

Check "Export the clean EEG spectral report", "Export the transposed EEG spectral report" or both.

**"Choose to filename to save the exported files in the step '3-Output File'"**

Choose the file in "Filename" before clicking "Run".

**"The edited value ... is outside the frequency bins available. Try again."**

The limits of a band must be within "Frequency bins available [low, high[". Add the reports in "Input Files" first.

**A band of the transposed report is empty**

A band whose bins are not all in a report is left empty for that channel. Use band limits that are limits of the frequency bins.

**A relative band was dropped**

Duplicated frequency bands, and relative bands with the same numerator, are dropped, with a message. The variable names of the transposed report hold only the numerator.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**The frequency bands**

A band includes its low frequency bin and excludes its high one, [low, high[, so the power of a frequency bin is never averaged twice in two adjacent bands.
For example, with bins of 0.5 Hz, the band 1-4 Hz holds the 6 bins that start at 1, 1.5, 2, 2.5, 3 and 3.5 Hz.
Use band limits that are limits of the frequency bins. A band whose bins are not all in a report is left empty for that channel.

The power of a band is the sum of the power of its frequency bins.

**The modules**

The process of the tool reads the reports, removes and renames the channels, adds the ROIs and writes the clean and the transposed reports with :ref:`module_psacohortreview`.

References
----------

The tool has no reference.

Version history
---------------

* v2.0.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.4.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Update UI to support elapsed clock time and sleep-stage time.

* v2.5.0 : Distributed with CEAMS package version 7.4.0 — Snooz 1.0.0
   - Show subjects without selected channel or ROI and let users skip them during analysis.

* v2.6.1 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
   - Adapted to the per-annotation reports of the Power Spectral Analysis tool, which now have the same distributions as the per-stage reports (total, per clock hour, per sleep cycle); the "Distribution per annotation" option was removed.
   - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.6.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
   - Redesigned the pages and the step descriptions of the tool.
   - Corrected the example of the variable names of the transposed report (``total_act``), the name of step 3 (Output File), and the output files, which are replaced (not appended).
   - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.

.. _Sleep_Bouts:

===============================
Report Sleep Bouts
===============================

What it does and what you get
-----------------------------

This tool reports statistics about Sleep bouts from Polysomnography (PSG) files.

Sleep bouts are defined as continuous periods of three sleep stage combinations

   1. Continuous period of N2 and N3 stages
   2. Continuous period of N2, N3 and REM stages
   3. Continuous period of REM stage alone

.. image:: ./Report_Sleep_Bouts/bouts_figure.png
   :width: 600
   :alt: A row of sleep stages W, W, W, N1, N2, N2, N3, R, R, N1, W with the N2-N3 bout, the REM bout and the N2-N3-REM bout that joins them, as drawn in the introduction of the tool
   :align: center
.. rst-class:: center-caption

**Figure 1:** Example of sleep stages: an N2–N3 bout, then a REM bout. Together, they form an N2–N3–REM bout.

The output is a TSV (Tab Separated Values) file containing one row per recording, including the ten longest sleep bouts, as well as the mean and standard deviation of both the ten longest and all sleep bouts for each combination listed above (see `Results`_).

To see the complete list of variables included in the report, see :ref:`Sleep_bouts_report_csv`.

Before you start
----------------

**PSG files**

Start by opening your PSG files (.edf, .sts or .eeg).

- **European Data Format (EDF)** :

  The annotation file (a .tsv file in the Snooz format) is required with the .edf file. Both files must be saved in the same directory and share the exact same filename.

- **Stellate format (up to version 6.2)** :

  The corresponding .sig file is required with the .sts. Both files must be saved in the same directory and share the exact same filename.

- **NATUS format (version 9.1)** :

  (*CEAMS users only*) The entire NATUS subject folder is required.

For more details on accepted formats, see :ref:`accepted_format`. The "Input Files" step checks the annotation file of each file (see :ref:`annotation_check`).

**Sleep stages**

The bouts are computed from the sleep stages of the annotation file. Score the sleep stages first.

.. _Sleep_Bouts_run:

Run it step by step
-------------------

The example uses the two NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, saved with their Snooz .tsv annotation files in ``E:/NSRR`` (see :ref:`first_analysis`), with the defaults of the tool.

**1. "Input Files"**

Click "Add files" or "Add folders". Each file gets the mark of the check of its annotation file, and "Annotation check" under the list sums it up (see :ref:`annotation_check`). No channel is needed.

.. image:: ./Report_Sleep_Bouts/bouts_input_files.png
   :width: 600
   :alt: The step Input Files with the two NSRR recordings and the annotation check saying the annotations of the 2 files look valid
   :align: center

**2. "Output File"**

#. In "Filename", click "Choose file" and choose the .tsv file of the report.
#. In "Durations of the sleep bouts", choose "Export values in seconds" (default) or "Export values in epochs".
#. Click "Run".

If the file already exists, the results are added at the end of it. A file describing the variables (``_info``) is written next to it when it is created.

In the example, choose ``E:/NSRR/sleep_bouts.tsv`` and keep "Export values in seconds".

.. image:: ./Report_Sleep_Bouts/bouts_output.png
   :width: 600
   :alt: The step Output File with the file E:/NSRR/sleep_bouts.tsv and the durations exported in seconds
   :align: center

Results
-------

In the example, the run took about a second. It wrote ``E:/NSRR/sleep_bouts.tsv`` (2 rows, 43 columns) and its information file ``sleep_bouts_info.tsv``.

See :ref:`Sleep_bouts_report_csv` for the variable definition. In the example, some of the columns are as below (durations in seconds). ``N2_N3_1`` is the 1st longest bout of N2 or N3 sleep, ``N2_N3_1_10_mean`` the mean of the 1st 10 longest bouts of N2 or N3 sleep, ``N2_N3_mean`` the mean of the bouts of N2 or N3 sleep, ``N2_N3_R_1`` the 1st longest bout of N2, N3 and REM sleep, and ``R_1`` the 1st longest bout of REM sleep, as in the information file of the report.

.. list-table::
   :widths: 22 13 18 13 13 13
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - filename
     - N2_N3_1
     - N2_N3_1_10_mean
     - N2_N3_mean
     - N2_N3_R_1
     - R_1
   * - learn-nsrr01.edf
     - 1980
     - 1353.0
     - 810.0
     - 2490
     - 840
   * - learn-nsrr02.edf
     - 3540
     - 1461.0
     - 648.9
     - 3570
     - 1320

A recording with fewer than ten bouts of a combination has empty cells for the missing bouts.

**Report information**

.. toctree::
   Report_Sleep_Bouts/Sleep_bouts_report_csv

Troubleshooting
---------------

**A file has a red or amber mark in "Input Files"**

The check of its annotation file found a problem to fix (red) or a note (amber). Point at the file to read what was found and what to do (see :ref:`annotation_check`).

**The report has more lines than expected**

New recordings are added at the end of the report at each run. Choose a new file in "Output File" for a new analysis.

**The values are not in seconds**

"Export values in epochs" gives the durations as numbers of epochs. Choose "Export values in seconds" to multiply them by the length of an epoch.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**The bouts**

A bout is a run of consecutive epochs whose stages are all in the combination. Any other stage ends it. The stage 4 of Rechtschaffen and Kales (R&K) counts as N3. The ten longest bouts of each combination are sorted from the longest to the shortest.

**The modules**

The process of the tool reads the recordings with :ref:`module_psgreader` and computes the bouts and writes the report with :ref:`module_sleepbouts`.

References
----------

The tool has no reference.

Version history
---------------

* v2.1.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.2.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - UI improvements for consistent tool and input file descriptions.

* v2.3.0 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Excluded filename path from the output report.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.3.2 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool, including Input Files, shared with other tools, with a new illustration of the sleep bouts.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - The “Input Files” step checks the annotations of each file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error. See :ref:`annotation_check`.
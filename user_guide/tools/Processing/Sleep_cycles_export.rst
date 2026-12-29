.. _Sleep_cycles_export:

===============================
Report Sleep cycles
===============================

What it does and what you get
-----------------------------

This tool computes and report the sleep cycles. It delimits the sleep cycles (NREM and REM periods) in the sleep stages of your PSG files, following the definition of :ref:`Sleep_Cycles_definition`, and gives

* the Sleep Cycle Cohort file, the start and duration (s) of each NREM and REM period of all the recordings (.tsv file);
* the hypnogram image of each recording, with its sleep cycles;
* for each recording, the sleep stages and sleep periods events next to the PSG file, and a log file of the warnings when there are some.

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

The analysis is based on the sleep stages, but information from the PSG header file is also required. Score the sleep stages first.

.. _Sleep_cycles_export_run:

Run it step by step
-------------------

The example uses the two NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, saved with their Snooz .tsv annotation files in ``E:/NSRR`` (see :ref:`first_analysis`), with the criteria "Aeschbach 1993" (default of the tool).

**1. "Input Files"**

Click "Add files" or "Add folders". Each file gets the mark of the check of its annotation file, and "Annotation check" under the list sums it up (see :ref:`annotation_check`). No channel is needed.

.. image:: ./Sleep_cycles_export/cycles_input_files.png
   :width: 600
   :alt: The step Input Files with the two NSRR recordings and the annotation check saying the annotations of the 2 files look valid
   :align: center

**2. "Cycle Definition"**

Select or edit your sleep cycle criteria.

#. In "Period duration criteria", choose "Minimum Criteria", "Feinberg and Floyd 1979" or "Aeschbach 1993" (default). Choosing criteria sets the settings below to their values, and the criteria are described at the end of the page ("About the selected criteria").
#. Optionally, change "Minimum duration of the REM periods" ("First cycle", "Middle cycles", "Last cycle", in min). A REM period shorter than its minimum duration is joined to the preceding one.
#. Optionally, change "Incomplete cycles" ("Include SOREMP", "Include incomplete ending", "Include all") and "Move the end of the REM period".

The drawing under "About the sleep cycles" shows the minimum durations of the NREM and REM periods of the selected criteria. The settings are described in `Settings and algorithm details`_.

In the example, keep "Aeschbach 1993".

.. image:: ./Sleep_cycles_export/cycles_definition.png
   :width: 600
   :alt: The step Cycle Definition with the criteria Aeschbach 1993, REM periods of at least 0.5, 5 and 0.5 min, the three incomplete cycles options and the end of the REM period moved
   :align: center

**3. "Output Files"**

#. In "Cohort report (.tsv)", click "Choose" and choose the .tsv file of the Sleep Cycle Cohort file.
#. In "Hypnogram images (.pdf)", write the "Suffix" of the hypnogram images (for example ``_hyp``).
#. Click "Run".

In the example, choose ``E:/NSRR/cycles.tsv`` and the suffix ``_hyp``.

.. image:: ./Sleep_cycles_export/cycles_output.png
   :width: 600
   :alt: The step Output Files with the cohort report E:/NSRR/cycles.tsv and the suffix _hyp of the hypnogram images
   :align: center

Results
-------

In the example, the run took a few seconds. It wrote, in ``E:/NSRR``, the cohort file ``cycles.tsv`` (7 NREM periods and 6 REM periods for ``learn-nsrr01``, 5 and 5 for ``learn-nsrr02``), the hypnogram images ``cycles_learn-nsrr01_hyp.pdf`` and ``cycles_learn-nsrr02_hyp.pdf``, and the files ``learn-nsrr01_stage_cycle.tsv`` and ``learn-nsrr02_stage_cycle.tsv``. There was no warning, so no log file.

**Sleep Cycle Cohort file**

* The start and duration (s) of each NREM and REM period are saved in a .tsv (tab separated values) file defined by the user.
* The file includes 6 columns, group, name, start_sec, duration_sec, channels and time elapsed(HH:MM:SS).
* Each row corresponds to a period and the group identifies the PSG recording.
* New PSG recording are added in the .tsv file if it exists otherwise it is created.

In the example, the first rows of ``cycles.tsv`` are

.. code-block:: text

   group             name   start_sec  duration_sec  channels  time elapsed(HH:MM:SS)
   learn-nsrr01.edf  nremp  2580.0     2340.0        ['']      0:43:0.0
   learn-nsrr01.edf  remp   4920.0     570.0         ['']      1:22:0.0
   learn-nsrr01.edf  nremp  5490.0     3840.0        ['']      1:31:30.0

**Hypnogram images**

* The hypnogram of each PSG is saved in the folder of the cohort file, named after the cohort file and the PSG file, then the suffix (for example ``cycles_learn-nsrr01_hyp.pdf``).
* Without an extension in the suffix, the image is saved as a .pdf file (.png is also supported).

**Sleep Cycle specific to each PSG opened**

* The sleep stages and sleep periods events are saved in a .tsv file next to the PSG file (``<PSG filename>_stage_cycle.tsv``), in the groups stage, nremp, remp and cycle.
* If the sleep cycles delimitation gives warnings, they are written in a log file next to the PSG file (``<PSG filename>_Cycle_WARNING.txt``).

Troubleshooting
---------------

**A file has a red or amber mark in "Input Files"**

The check of its annotation file found a problem to fix (red) or a note (amber). Point at the file to read what was found and what to do (see :ref:`annotation_check`).

**"Define the file to save the sleep cycles for the cohort in step '3-Output Files'"**

Choose the "Filename" of "Cohort report (.tsv)" in "Output Files" before clicking "Run".

**The cohort file has more lines than expected**

New recordings are added at the end of the cohort file at each run. Choose a new file for a new analysis.

**A file "_Cycle_WARNING.txt" is next to the PSG file**

The delimitation found something to check, such as a REM period fusion or a sleep onset in REM period (SOREMP). Read the file, and change the criteria in "Cycle Definition" if needed.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

.. _Sleep_Cycles_definition:

Definition of Sleep Cycles
^^^^^^^^^^^^^^^^^^^^^^^^^^

Sleep cycles typically last around 90 minutes to 2 hours, during which time the brain cycles from slow-wave sleep to REM sleep. Sleep cycles are succession of NREM-REMs periods.

**Definition of NREM Period (NREMP)**

* First NREMP begins at the first NREM stage of the recording.
* Central NREMPs begin at the next NREM stage following a REMP end.
* The NREMP ends at the start of a REMP.

**REM Period (REMP)**

* The REMP ends when there are 15 min without an R stage (except at the last cycle).
* The end is defined as the last R stage of the REMP or the beginning of the next NREMP.
* The REMP begins at the first stage R.

The hypnogram below (learn-nsrr01, minimum criteria) shows six complete sleep cycles (NREMP + REMP), labeled C1 to C6 above it, and one incomplete cycle at the end of the night, in gray.
The Y-axis indicates sleep stages, and the X-axis shows time from recording start (hours).
NREM periods appear in blue and REM periods in green.

.. image:: ./Sleep_cycles_export/cycles_figure.png
   :width: 700
   :alt: Hypnogram of learn-nsrr01 and its sleep cycles C1 to C6, NREM periods in blue, REM periods in green and an incomplete cycle in gray, as drawn in the introduction of the tool
   :align: center
.. rst-class:: center-caption

**Figure 1:** Hypnogram of learn-nsrr01 and its sleep cycles (minimum criteria), six complete cycles (C1–C6), each a NREM period (blue) then a REM period (green), and an incomplete cycle at the end of the night (gray).

**The criteria**

Choosing criteria in "Period duration criteria" sets the other settings of "Cycle Definition" to their values.

* "Minimum Criteria", generally used in the clinic. NREM periods of at least 0.5 min, REM periods of at least 0.5 min, stages N1, N2, N3, N4 and R, the end of the REM period not moved.
* "Feinberg and Floyd 1979" [1]. NREM periods of at least 15 min (5 min to validate the last cycle), REM periods of at least 0.5 min (first cycle) and 5 min (middle and last cycles), stages N2, N3, N4 and R, the end of the REM period moved.
* "Aeschbach 1993" [2], the default of the tool. NREM periods of at least 15 min (5 min to validate the last cycle), REM periods of at least 0.5 min (first and last cycles) and 5 min (middle cycles), stages N2, N3, N4 and R, the end of the REM period moved.

With the three criteria, the three options of "Incomplete cycles" are checked. "Mice Criteria" is not available.

**Incomplete cycles**

A cycle is incomplete when its NREM or REM period does not meet the minimum duration.

* "Include SOREMP", include incomplete cycle because of SOREMP (Sleep Onset in REMP).
* "Include incomplete ending", include the last cycle even if incomplete.
* "Include all", include any incomplete cycles even middle sleep cycles.

**End of the REM period**

With "Move the end of the REM period", the end of the REM period is moved to the start of the following NREM period, so there is no gap between two cycles.

**The modules**

The process of the tool reads the recordings with :ref:`module_psgreader`, delimits the sleep cycles with :ref:`module_sleepcyclesdelimiter`, draws the hypnograms with :ref:`module_hypnogram`, and writes the .tsv files with :ref:`module_tsvwriter`.

References
----------

[1] Feinberg, I., & Floyd, T. C. (1979). Systematic trends across the night in human sleep cycles. *Psychophysiology*, *16*\ (3), 283–291. https://doi.org/10.1111/j.1469-8986.1979.tb02991.x

[2] Aeschbach, D., & Borbély, A. A. (1993). All-night dynamics of the human sleep EEG. *Journal of Sleep Research*, *2*\ (2), 70–81. https://doi.org/10.1111/j.1365-2869.1993.tb00065.x

Version history
---------------

* v2.1.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.4.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0 
    - Refactor hypnogram plotting to use contours instead of filled bars, and add background colors.
    - Fix Aeschebach method to support two REMPs without NREM between.
    - Improve path, filename, and extension handling for sleep cycle warning log file.

* v2.7.1 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Added support for an empty list of annotations in the TSV Writer module.
    - Fixed sleep cycle handling for a single NREM period without REM
    - Updated UI pictures.
    - Removed absolute PSG paths from the output report
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.7.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool, including those shared with other tools (Input Files, Cycle Definition).
    - Corrected the Output Files page: the hypnogram images are saved in the folder of the cohort report, and the log file is written only when there are warnings.
    - Replaced the hypnogram image of the introduction with a drawing in the colors of the theme (same recording and cycles).
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - The “Input Files” step checks the annotations of each file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error. See :ref:`annotation_check`.
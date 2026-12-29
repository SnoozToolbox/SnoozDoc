.. _Sleep_Report:

===============================
Report Sleep Variables
===============================

What it does and what you get
-----------------------------

**Sleep Report, Events Sleep Report, and Temporal Links Report**

This tool generates three types of reports:

* **Sleep Report**

   The distribution of sleep stages across sleep cycles, thirds, and halves of the night. It also highlights the transitions between different sleep stages.
   To look at the report variables and their definitions, see :ref:`sleep_report_info_csv`.


* **Events Sleep Report**

    A breakdown of selected events based on the report criteria, categorized by sleep stage, cycle, and thirds and halves of the night.
    Predefined report criteria included in Snooz are the Arousals Report, the Bruxism Report, four PLM reports, the Respiratory Events Report, the Snoring report and the events reports without criteria.
    To look at the report variables and their definitions, see :ref:`event_report_info_csv`.

* **Temporal Links Report**

   The events of two events reports that occur together. One event starts within the analysis window (0.5 s by default) after the start or the end of the other, or the two events overlap. For example, arousals that start just after the end of respiratory events.
   To look at the report variables and their definitions, see :ref:`temporal_links_report_info_csv`.

The "Sleep Reports" are .tsv files. Each row corresponds to a PSG recording and each column to a variable (see `Results`_).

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

For more details on accepted formats, see :ref:`accepted_format`.

**Sleep stages and events**

The reports are generated from the sleep stages and the events of the annotation file, but the header of the PSG file is also needed. A file without sleep stages is not added to the list.

**Sleep cycles**

Define the sleep cycles criteria for your study (see `Settings and algorithm details`_).

.. _Sleep_Report_run:

Run it step by step
-------------------

The example uses the two NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, saved with their Snooz .tsv annotation files in ``E:/NSRR`` (see :ref:`first_analysis`). It generates the sleep report, the Respiratory Events Report on the hypopneas, the Arousals Report on the arousals, and the temporal links between the two, with the defaults of the tool.

**1. "Input Files"**

Click "Add" or "Add from folder" to add your PSG files. Select a file in "PSG files" to see the information of its subject in "Subject information" and "Measurements". This information is read from the PSG file and written in the reports, and your changes are kept for the selected file. Check "De-identify all files" to leave the first name, the last name and the birthdate of all the files out of the reports.

In the example, add the two recordings.

.. image:: ./Sleep_Report/sleep_report_input.png
   :width: 600
   :alt: The step Input Files with the two NSRR recordings and the subject information of learn-nsrr01
   :align: center

**2. "Events Report"**

The annotations included in your annotation files are listed in order to allow you to select groups of events or directly names of events.

#. Select a file in "PSG files", then an event group or name in "Events".
#. In "Reports", choose a predefined report in the scrolling menu, then click "Add" (this file) or "Add to all files". An events report must be added to an event group or name.
#. The "Selection criteria" card details the criteria defined for the selected report.

The scrolling menu lists the predefined events report

* Arousals Report
* Bruxism Report
* PLMS Report-sleep only
* PLM Total Report-recording time
* PLM Report-awake in sleep period
* PLM Report-before sleep onset
* Respiratory Events Report
* Snoring report
* Events report without criteria-sleep only
* Events report without criteria-EOG_Phasic
* Events report without criteria-EOG_Tonic

.. note::

   It is also possible to "Combine events" to create a new group of events.

.. note::

   You can also create a new report with your criteria ("Create new report"), or change the criteria of the selected report ("Modify").

.. note::

   By default, only the events reports are generated ("Events reports (.tsv)" in "Output format"), but it is possible to generate the list of events included in each report ("List of the events of each report (.tsv)").

In the example, select the group ``Hypopnea``, choose "Respiratory Events Report" and click "Add to all files", then select the group ``Arousal ()``, choose "Arousals Report" and click "Add to all files".

.. image:: ./Sleep_Report/sleep_report_events.png
   :width: 600
   :alt: The step Events Report with the Arousals Report added to the group Arousal () and its selection criteria, a duration of 3 to 30 s in sleep only
   :align: center

**3. "Temporal Links"**

Check the pairs of events reports to link, among the events reports added in step 2. The events of the 1st report are called events 1, and the events of the 2nd report events 2. Select a file to see its pairs, then click "Apply to all files" to check the same pairs in all the files.

The analysis window ("Analysis window", 0.5 s by default) is the maximum delay between the start or the end of an event and the start of the linked event (see `Settings and algorithm details`_).

.. warning::

   Make sure the "Temporal links reports (.tsv)" option is checked to generate the temporal links reports.

In the example, check the pair "Respiratory Events Report:Hypopnea" and "Arousals Report:Arousal ()", then click "Apply to all files".

.. image:: ./Sleep_Report/sleep_report_links.png
   :width: 600
   :alt: The step Temporal Links with the pair Respiratory Events Report then Arousals Report checked and the analysis window 0.5 s
   :align: center

**4. "Generate Reports"**

#. In "Output directory", click "Choose" and choose the folder of all the reports.
#. In "Report prefix", write the label added to each report (default ``my_report``).
#. Check that "Generate the sleep report" is checked, and check the lists of the events reports and of the temporal links reports (the number after a report is its number of files). Go back to a step to fix the lists.
#. Click "Run".

The number of sleep cycles reported is set in "Hours and Cycles" (see `Settings and algorithm details`_).

In the example, choose ``E:/NSRR/reports`` and keep the prefix ``my_report``.

.. image:: ./Sleep_Report/sleep_report_generate.png
   :width: 600
   :alt: The step Generate Reports with the output directory E:/NSRR/reports, the prefix my_report, the two events reports and the temporal links report
   :align: center

Results
-------

In the example, the run took a few seconds. It wrote, in ``E:/NSRR/reports``, each report with its information file (2 lines each, one per recording)

* ``my_report.tsv``, the sleep report (260 columns), and ``my_report_info.tsv``;
* ``my_report_Respiratory_Events_Report.tsv`` and ``my_report_Arousals_Report.tsv``, the events reports (128 columns), and their ``_info.tsv`` files;
* ``my_report_temporal_link-Respiratory Events Report-Arousals Report.tsv``, the temporal links report (50 columns), and its ``_info.tsv`` file.

The filenames start with the prefix, ``<prefix>.tsv`` for the sleep report, ``<prefix>_<report name>.tsv`` for the events and temporal links reports. Each variable is defined in the _info.tsv file generated with the report, see the pages below.

.. warning::

   The data are appended. Each report gets one row per PSG recording, added at the end of the file when it exists.

**Sleep report**

In the example, some of the columns are as below. ``time_in_bed_min`` is the total elapsed time between lights-off (first stage scored as awake or asleep) and lights-on (end of last stage scored as awake or asleep), ``sleep_period_min`` the duration of the sleep period defined as the time between the sleep onset and the last sleep stage (N1,N2,N3,R) in minutes, ``total_sleep_min`` the total sleep time, ``sleep_efficiency`` the time spend in a sleep stage over the total time in bed (TIB) x 100, ``total_N3_min`` and ``total_R_min`` the total time spent in N3 and in REM stage during the sleep period in minutes, as in the information file of the report.

.. list-table::
   :widths: 20 14 14 14 14 12 12
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - filename
     - time_in_bed_min
     - sleep_period_min
     - total_sleep_min
     - sleep_efficiency
     - total_N3_min
     - total_R_min
   * - learn-nsrr01
     - 682.0
     - 494.0
     - 433.0
     - 63.49
     - 8.5
     - 119.0
   * - learn-nsrr02
     - 597.5
     - 430.0
     - 357.5
     - 59.83
     - 92.5
     - 60.0

**Events reports**

``total_evt_count`` is the total number of events and ``total_evt_index`` the number of events per hour in asleep stage, as in the information file of the report.

.. list-table::
   :widths: 30 20 20 15 15
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - report
     - filename
     - event_group
     - total_evt_count
     - total_evt_index
   * - Respiratory Events Report
     - learn-nsrr01
     - Hypopnea
     - 340
     - 46.00
   * - Respiratory Events Report
     - learn-nsrr02
     - Hypopnea
     - 100
     - 16.78
   * - Arousals Report
     - learn-nsrr01
     - Arousal ()
     - 151
     - 20.43
   * - Arousals Report
     - learn-nsrr02
     - Arousal ()
     - 38
     - 6.38

**Temporal links report**

In ``learn-nsrr01``, ``overlap_count`` (overlaps of events1 and events2, number) is 19, ``1end_before_2start_count`` (event1 ends before the event 2 starts, number) is 3, and ``evt1_linked_count`` (event 1 linked, number of events 1 linked) is 23, so 23 hypopneas of the report are followed by or overlap an arousal. In ``learn-nsrr02``, 3 hypopneas overlap an arousal.

**Report information**

.. toctree::
   Sleep_Report/sleep_report_info_csv
   Sleep_Report/event_report_info_csv
   Sleep_Report/temporal_links_report_info_csv

Troubleshooting
---------------

**A file is not added to the list**

A file without sleep stages (not scored) is not added. Score the sleep stages first, or import them (see :ref:`accepted_format`).

**"The output file has to be defined by the user"**

Choose the "Output directory" in "Generate Reports" before clicking "Run".

**The report has more lines than expected**

New recordings are appended to the reports at each run. Choose a new folder or a new prefix in "Generate Reports" for a new analysis.

**No temporal links report is written**

Check at least one pair in "Temporal Links" for each file ("Apply to all files"), and check "Temporal links reports (.tsv)".

**A report is missing for some files**

"Add to all files" lists the files without the selected event group or name. These files get no report for this event.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**The temporal links**

The analysis window (0.5 s by default) is the maximum delay between the start or the end of an event and the start of the linked event. Two events are linked when

* **After a start**: one event starts within the analysis window after the start of the other.
* **After an end**: one event starts within the analysis window after the end of the other.
* **Overlap**: the two events overlap in time (the analysis window is not used).

For each case, in both orders (events 1 then events 2, and events 2 then events 1), the report gives the number of links, the index per hour and the percentage of events 1 and events 2 linked, plus the mean delay (s) after a start or an end. It also counts the events linked in at least one case.

The index per hour uses the total sleep time, or the period of the events reports, the recording time (bruxism, PLM recording time), the time before sleep onset, or the time awake in the sleep period.

**The selection criteria of the events reports**

The criteria are applied to the list of events for inclusion in the events report, see :ref:`event_report_info_csv`. The criteria of the predefined reports are

* Arousals Report, duration 3 to 30 s, sleep only
* Bruxism Report, duration 0.5 to 100 s, recording time
* PLMS Report-sleep only, PLM Total Report-recording time, PLM Report-awake in sleep period and PLM Report-before sleep onset, duration 0.5 to 10 s, interval 5 to 90 s, minimum count 4, end period after 15 min (20 min for PLM Total Report-recording time), respiratory events -3.5 to 8 s
* Respiratory Events Report, duration of at least 10 s, sleep only
* Snoring report, duration of at least 1 s, sleep only
* Events report without criteria-sleep only, -EOG_Phasic and -EOG_Tonic, no criteria, in sleep only or in the EOG_Phasic or EOG_Tonic events

**Hours and Cycles**

"Maximum number of sleep cycles" (default 6) of the reports, on the page "Hours and Cycles" under "Optional settings" in the steps column. The cycles after this number are not reported. The number of hours is not used, the reports have no values per hour.

**Sleep Cycles**

| **Common settings**
| Define the sleep cycles criteria for your study, in "Sleep Cycles" under "Common settings" in the steps column.
| For more information, see :ref:`Sleep_Cycles_definition`.

**The modules**

The process of the tool reads the recordings with :ref:`module_psgreader`, delimits the sleep cycles with :ref:`module_sleepcyclesdelimiter`, writes the sleep report with :ref:`module_sleepreport`, the events reports with :ref:`module_eventsleepreport` and the temporal links reports with :ref:`module_eventtemporallink`.

References
----------

The tool has no reference.

Version history
---------------

* v2.1.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.6.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Removed the unused variable total_sleep_percent from the sleep report.
    - Added time_in_bed_min (TIB): total time between lights-off and lights-on.
    - Added sleep_period_min (SPT): duration between sleep onset and the last scored sleep stage (N1, N2, N3, R).
    - Updated the definition of sleep_efficiency: time spent in sleep stages over TIB x 100.
    - Added sleep_maintenance_efficiency: time spent in sleep stages over SPT x 100.
    - Improved path, filename, and extension handling for sleep cycle warning log file.
    - Fixed Subject Info synchronization between the UI and sleep report output.

* v2.9.1 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Added new events report without criteria-EOG_phasic and without criteria-EOG_tonic.
    - Ensured the multilingual PSG header reader uses UTF-8 encoding to generate valid UTF-8 reports.
    - Fixed an issue where the sex value in the UI did not match the exported report.
    - Added `id1` and `id2` fields to event and temporal link reports.
    - Fixed event list filename generation when using filtered selection groups and names.
    - Fixed cleanup of the temporal link model in the UI.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.9.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool, including the Sleep Cycles page shared with other tools.
    - Corrected the introduction: the report filenames start with the prefix (not a suffix), and the list of the predefined events reports.
    - Clarified the definition of the temporal links in the introduction and in the Temporal Links step.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - The “Input Files” step checks the annotations of each file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error, instead of the question about missing annotation files and the table of sleep stage warnings. See :ref:`annotation_check`.
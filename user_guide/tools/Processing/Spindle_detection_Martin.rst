.. _Spindle_detection_Martin:

===============================
Detect Spindles with Martin
===============================

What it does and what you get
-----------------------------

A spindle is "a train of distinct waves with frequency 11-16 Hz (most commonly 12-14 Hz) with a duration ≥0.5 s, usually maximal in amplitude using central derivations" [1]

This tool allows for the detection of spindles in specific sleep stages using the algorithms from Martin et al. (2013) [2].

The single parameter of the algorithm, "the percentile threshold," is editable, with the default value set to 95.

The tool gives

* the spindle events detected, added into the annotation file (.tsv, .STS or .ent), one event per spindle and channel;
* optionally, the spindle characteristics averaged by subject level, a cohort report with one row per recording and channel (see `Results`_);
* optionally, the spindle characteristics by event level, one file per recording with one row per spindle.

Before you start
----------------

**PSG files**

- **European Data Format (EDF)** :

  The annotation file (a .tsv file in the Snooz format) is required with the .edf file. Both files must be saved in the same directory and share the exact same filename.

- **Stellate format (up to version 6.2)** :

  The corresponding .sig file is required with the .sts. Both files must be saved in the same directory and share the exact same filename.

- **NATUS format (version 9.1)** :

  (*CEAMS users only*) The entire NATUS subject folder is required.

For more details on accepted formats, see :ref:`accepted_format`.

**Sleep stages**

The spindles are detected in the sleep stages chosen in "Detection Settings", so the annotation files must hold the sleep stages. The "Input Files" step checks them for each file (see :ref:`annotation_check`). If you do not have them, score the sleep stages first, for example with :ref:`YASA_Automatic_Sleep_Scoring`.

**Channels**

One or more EEG channels per recording, usually central derivations [1]. Each selected channel is analyzed on its own.

**Artifacts**

To exclude the artifacts from the detection, they must be previously detected and saved in the annotation file, for example with :ref:`Artifact_Detection`. They are selected in "Non valid events".

.. _Spindle_detection_Martin_run:

Run it step by step
-------------------

The example detects the spindles of the channels ``EEG`` and ``EEG(sec)`` of the two NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, saved with their Snooz .tsv annotation files in ``E:/NSRR`` (see :ref:`first_analysis`), with the defaults of the tool.

**1. "Input Files"**

Start by opening your PSG files (.edf, .sts or .eeg). Click "Add files" or "Add folders". Each file gets the mark of the check of its annotation file, and "Annotation check" under the list sums it up (see :ref:`annotation_check`).

Select a file in "PSG files" to see its montages and its channels, check that its montage is ticked in "Montages", and tick its EEG channels in "Channels". Do it for each file. In the example, tick ``EEG`` and ``EEG(sec)``.

.. image:: ./Spindle_detector_Martin/martin_input_files.png
   :width: 600
   :alt: The step Input Files with the two NSRR recordings and the channels EEG and EEG(sec) ticked
   :align: center

**2. "Non valid events"**

Select events to disable the spindle detection, such as the artifacts. A spindle that overlaps a selected event is discarded, and the signal of the selected events is not used to compute the thresholds of the detector.

.. warning::

   Artefacts must be previously detected and saved in the annotation file.

In the example, nothing is selected.

**3. "Detection Settings"**

| The user must define the following parameters:
|  **"Spindle duration"**: Define the minimum and maximum duration of retained spindles (0.5 to 2.5 s by default).
|  **"Sleep stages"**: Choose the sleep stage(s) in which to detect spindles (N2 and N3 by default).
|  **"Sleep cycles"**: Optionally detect spindles only within sleep cycles ("Detection in sleep cycles only"), and optionally exclude REM periods ("Exclude REM periods") or NREM periods ("Exclude NREM periods") from the analysis.

Keep "Detect spindles" to detect new spindles. "Analyze the spindles already detected" exports the characteristics of the spindles already saved in the annotation files, without a new detection (see `Settings and algorithm details`_).

In the example, keep the defaults.

.. image:: ./Spindle_detector_Martin/martin_detection.png
   :width: 600
   :alt: The step Detection Settings with the spindle duration 0.5 to 2.5 s, the stages N2 and N3, the detection in the sleep cycles only, the REM periods excluded and Detect spindles
   :align: center

The threshold of the detector and the group and name of the spindle events are in "Martin", under "Detection Settings" in the steps column. The spindle events are added with the group ``spindle`` and the name ``a4``. The defaults work for a first run.

.. image:: ./Spindle_detector_Martin/martin_settings.png
   :width: 600
   :alt: The page Martin with the group spindle, the name a4, the percentile 95, the threshold computed for each sleep cycle and the refined onset and duration
   :align: center

**4. "Output Files"**

Select which reports to generate. The spindle events are added to the annotation files even when no report is chosen.

#. To get the cohort report, check "Detailed report for the cohort", click "Choose" and choose the .tsv file.
#. To get one file per recording with the characteristics of each spindle, check "Characteristics of each spindle".
#. Click "Run".

The number of hours and sleep cycles reported as separate columns in the cohort report are set in "Hours and Cycles", and the sleep cycles in "Sleep Cycles" (see `Settings and algorithm details`_).

In the example, check both and choose ``E:/NSRR/spindle_martin_cohort.tsv``.

.. image:: ./Spindle_detector_Martin/martin_output_files.png
   :width: 600
   :alt: The step Output Files with the cohort report E:/NSRR/spindle_martin_cohort.tsv and the characteristics of each spindle checked
   :align: center

Results
-------

In the example, the run added 841 spindles to ``learn-nsrr01.tsv`` (365 on ``EEG``, 476 on ``EEG(sec)``) and 1175 to ``learn-nsrr02.tsv`` (600 on ``EEG``, 575 on ``EEG(sec)``), with the group ``spindle`` and the name ``a4``. It wrote the cohort report (4 rows) and two characteristics files.

**The annotation files**

The spindle events detected are added into the annotation file (.tsv, .STS or .ent). The spindles of an earlier run with the same group and name are replaced.

The event information is :

   * **group** : the group of the event.
   * **name** : the name of the event.
   * **start_sec** : the onset of the event in seconds (time elapsed from the lights off).
   * **duration_sec** : The duration of the event in seconds.
   * **channels** : The list of channels on which the events occurs.

In a Snooz .tsv annotation file, the name ends with ``@@`` and the channel of the event, for EDFbrowser (see :ref:`EDFbrowser_compatibility`).

.. code-block:: text

   group    name          start_sec  duration_sec  channels
   spindle  a4@@EEG       2597.36    0.6           ['EEG']
   spindle  a4@@EEG(sec)  2597.856   0.528         ['EEG(sec)']
   spindle  a4@@EEG(sec)  2664.816   0.744         ['EEG(sec)']

**Spindle characteristics averaged by subject level**

A file with the spindle characteristics averaged per subject (the file chosen in "Output Files"). One file for the cohort, one row per recording and channel. The spindle details are appended at the end of the cohort report if it exists.

The characteristics included are :

* spindle count
* spindle density (spindles per minute)
* the average spindle characteristics listed below
   - total (all selected stages)
   - per sleep stage
   - per sleep cycle
   - per clock hour
   - per hour spent in each sleep stage

.. note::
   RSAI (RMS Spindle Activity Index) is the sum of RMS-Duration products across all spindles. Other spindle characteristics are averaged values.

The file ``<name>_info.tsv``, written next to it, describes each column. See :ref:`spindle_Martin_cohort_info_csv` for the variable definition. In the example, the first columns of the totals in N2 and N3 stage are as below. ``total_N2N3_valid_min`` is the valid (no artifact) duration (min) of the sleep period in N2 and N3 stage minus the REM periods if excluded, ``total_N2N3_density`` the spindle density (count/min) in N2 and N3 stage and ``total_N2N3_dom_freq_Hz`` the spindle dominant frequency (Hz) where spectral energy is maximum, as in the information file of the report.

.. list-table::
   :widths: 25 20 20 20 20 20
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - filename
     - chan_label
     - total_N2N3_valid_min
     - total_N2N3_spindle_count
     - total_N2N3_density
     - total_N2N3_dom_freq_Hz
   * - learn-nsrr01
     - EEG
     - 257.5
     - 365
     - 1.42
     - 12.85
   * - learn-nsrr01
     - EEG(sec)
     - 257.5
     - 476
     - 1.85
     - 12.85
   * - learn-nsrr02
     - EEG
     - 274.5
     - 600
     - 2.19
     - 12.75
   * - learn-nsrr02
     - EEG(sec)
     - 274.5
     - 575
     - 2.09
     - 12.65

**Spindle characteristics by event level**

Files with the signal characteristic of each spindle event. One file per recording, one row per event, named ``<recording>_<name>.tsv``. Files are saved in a new folder named "spindles_characteristics" at the cohort report level. Without cohort report, the file is saved in the same folder as the PSG file (see `Troubleshooting`_).

The characteristics included are :

   * Duration (s)
   * Dominent frequency (Hz), where spectral energy is maximum
   * Average frequency (Hz) counting peaks
   * Peak-to-peak amplitude (µV)
   * Duration from onset to maximum peak-to-peak amplitude (s)
   * Root Mean Square (rms) amplitude (µV)
   * RMS-Duration products (µV*s)

The file ``<name>_info.tsv`` of the folder describes each column. See :ref:`spindle_Martin_characteristics_info_csv` for the variable definition. In the example, ``E:/NSRR/spindles_characteristics/learn-nsrr01_a4.tsv`` has 841 rows and ``learn-nsrr02_a4.tsv`` 1175 rows. ``stage`` is the sleep stage during which the spindle occurred (1=N1, 2=N2, 3=N3, 5=REM) and ``cycle`` the sleep cycle number (1-based), as in ``a4_info.tsv``.

.. code-block:: text

   group    name  start_sec  duration_sec  channels  stage  cycle  dom_freq_Hz  avg_freq_Hz  amp_pkpk_uV  peak_sec  amp_rms_uV  rms_dur_uVsec
   spindle  a4    2597.36    0.6           EEG       2      1      14.0         13.89        11.83        0.488     3.52        2.11
   spindle  a4    2597.856   0.528         EEG(sec)  2      1      12.4         12.5         10.47        0.368     3.2         1.69

**Report information**

.. toctree::
   Spindle_detector_Martin/spindle_Martin_characteristics_info_csv
   Spindle_detector_Martin/spindle_Martin_cohort_info_csv

Troubleshooting
---------------

**A file has a red or amber mark in "Input Files"**

The check of its annotation file found a problem to fix (red) or a note (amber). Point at the file to read what was found and what to do. The annotation file must hold the sleep stages (see :ref:`annotation_check`).

**A message says that the output file for the cohort has to be defined**

"Detailed report for the cohort" is checked in "Output Files" without a file. Click "Choose" and choose the .tsv file, or uncheck it.

**A message says "Nothing to process"**

"Analyze the spindles already detected" is chosen in "Detection Settings" and no report is checked in "Output Files". Check a report.

**No spindle characteristics file is written**

The files of "Characteristics of each spindle" are written when "Detailed report for the cohort" is also checked. Check both and choose the cohort report.

**Spindles of an earlier run are gone**

The new spindle events replace the events with the same group and name in the annotation file. Change the group or the name in "Martin" to keep the results of each run.

**Too many or too few spindles**

The threshold is a percentile of the RMS values of each channel, so the detector finds spindles in every recording, also when it has few true spindles. Raise "Percentile" in "Martin" to detect fewer spindles, and select the artifacts in "Non valid events".

**"Compute the threshold for each sleep cycle" checks "Detection in sleep cycles only"**

A threshold per sleep cycle needs the detection in the sleep cycles only. Uncheck "Compute the threshold for each sleep cycle" in "Martin" to detect spindles outside the sleep cycles, with one threshold per channel for the whole recording.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Detection Settings**

| **"Spindle duration"**: "Minimum duration" (default 0.5 s) and "Maximum duration" (default 2.5 s). Shorter and longer spindles are discarded.
| **"Sleep stages"**: N1, N2, N3 and R (default N2 and N3). R is not available when "Exclude REM periods" is checked, and the opposite.
| **"Sleep cycles"**: "Detection in sleep cycles only" (default checked), "Exclude REM periods" (default checked) and "Exclude NREM periods" (default not checked).
| **"Detections and/or analyses"**: "Detect spindles" (default) or "Analyze the spindles already detected". The second choice does not detect spindles. It analyzes the spindles previously detected and saved in the annotation file, with the event group and name defined in "Martin", and does not change the annotation files.

**Martin**

The single parameter of the algorithm, "the percentile threshold," is editable, with the default value set to 95.

| **"Spindle events"**: "Group" (default ``spindle``) and "Name" (default ``a4``) of the spindle events.
| **"Percentile"**: A spindle is detected when the RMS exceeds this percentile of the RMS values (default 95).
| **"Compute the threshold for each sleep cycle"**: One threshold per channel and sleep cycle (default checked). It turns on the detection in the sleep cycles only ("Detection Settings"). Otherwise, one threshold per channel for the whole recording.
| **"Refine the onset and duration of the detected events"**: The RMS is computed on a sliding window (at each sample) before the onset and after the end of each event to refine its onset and duration. A detected event keeps its length or becomes longer, never shorter (default checked).

Also named a4. Martin band-pass filters the EEG in the sigma band (11.1–14.9 Hz), computes the root mean square (RMS) on sliding windows (0.25 s long with a 0.25 s step), and then applies a threshold (95th percentile by default) [2].

**Filtering Information**

During feature extraction, the EEG signal is band-pass filtered in the sigma band (11.1-14.9 Hz; 30th order).
The filter is a Butterworth design implemented in second-order sections (SOS) and applied using bidirectional zero-phase filtering.
This approach preserves the desired magnitude response while eliminating phase distortion.

**Bandpass filter parameters**

- Type : IIR bandpass
- Family : Butterworth
- Frequency band : 11.1-14.9 Hz
- Order : 30 (internally halved before the forward and backward passes)
- Form : second-order sections (SOS)
- Application : bidirectional zero-phase filtering (filtfilt)

**Hours and Cycles**

"Maximum number of sleep cycles" (default 6) and "Maximum number of hours" (default 9) of the cohort report, on the page "Hours and Cycles" under "Output Files" in the steps column. The cycles and the hours after these numbers are not reported.

**Sleep Cycles**

| **Common settings**
| Define the sleep cycles criteria for your study, in "Sleep Cycles" under "Spindle Detection" in the steps column.
| For more information, see :ref:`Sleep_Cycles_definition`.

**The modules**

The process of the tool reads the recordings with :ref:`module_psgreader`, delimits the sleep cycles with :ref:`module_sleepcyclesdelimiter` and selects the epochs of the chosen stages with :ref:`module_sleepstageevents`. The signals are filtered in the sigma band by :ref:`module_filtersignal` and the non valid events are reset by :ref:`module_resetsignalartefact`. :ref:`module_movingrms` computes the RMS, :ref:`module_thresholdcomputation` the percentile threshold, :ref:`module_amplitudedetector` and :ref:`module_windowstosamples` detect the spindles and :ref:`module_a4preciseevents` refines their onset and duration. :ref:`module_discardevents` keeps the spindles of the chosen duration, :ref:`module_spindlesdetails` writes the reports and :ref:`module_psgwriter` writes the events in the annotation files.

References
----------

[1] Iber, C., Ancoli-Israel, S., Chesson, A. L., Jr., & Quan, S. F. (2007). *The AASM manual for the scoring of sleep and associated events: Rules, terminology and technical specifications*. American Academy of Sleep Medicine.

[2] Martin, N., Lafortune, M., Godbout, J., Barakat, M., Robillard, R., Poirier, G., Bastien, C., & Carrier, J. (2013). Topography of age-related changes in sleep spindles. *Neurobiology of Aging*, *34*\ (2), 468–476. https://doi.org/10.1016/j.neurobiolaging.2012.05.020

Version history
---------------

* v2.1.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.7.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Refactored the output report to distinguish between elapsed clock time and sleep-stage time. 
    - Added new variables representing the combined N2 + N3 stages.
    - Events are discarded during non-specific channel artifacts.
    - Fixed reporting of events starting at sleep stage transitions.
    - Improve path, filename, and extension handling for sleep cycle warning log file.

* v2.8.0 : Distributed with CEAMS package version 7.4.0 — Snooz 1.0.0
    - Add error handling workflow for PSG loading from workspaces and display failed files in the UI.
    - Add error handling workflow for duplicated sleep stages.

* v2.11.2 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Updated spindle characteristics files so that sleep cycle numbering starts at 1 instead of 0.
    - Added the Spindle RMS-Duration product and the duration from onset to maximum peak-to-peak amplitude to the spindle characteristics report.
    - Added the RMS Spindle Activity Index and the average duration from onset to peak to the cohort report.
    - Added the per-event characteristics dictionary file for the spindle characteristics report.
    - Ensured that the multilingual PSG header reader uses UTF-8 encoding to generate valid UTF-8 reports.
    - Cleaned up the introduction picture.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.12.0 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool, including those shared with other tools (Sleep Cycles, Input Files, Non valid events), with a new illustration of a spindle. The references are in APA style, with a DOI link.
    - Corrected the sigma band in the description of the Martin settings (11.1-14.9 Hz).
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - “Select all” and “Reset all files” in the “Non valid events” step are faster with many files. With no file selected, the search and “Select all” act on the events of all the files, and the search ignores the case.
    - The “Input Files” step checks the annotations of each file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error, instead of the question about missing annotation files and the table of sleep stage warnings. See :ref:`annotation_check`.
    - Prevented spindles from extending into artifacts, preserving the original behavior after a change to the ResetSignal module.

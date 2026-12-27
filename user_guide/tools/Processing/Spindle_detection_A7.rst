.. _Spindle_detection_A7:

===============================
Detect Spindles with A7
===============================

What it does and what you get
-----------------------------

A spindle is "a train of distinct waves with frequency 11-16 Hz (most commonly 12-14 Hz) with a duration ≥0.5 s, usually maximal in amplitude using central derivations" [1]

This tool allows for the detection of spindles in specific sleep stages using the algorithms from (Lacourse et al. 2019) [2].

The algorithm computes the absolute power (mean square) in the sigma band, the relative sigma power based on the power spectral density (PSD), and the covariance and correlation between the sigma-filtered and unfiltered EEG signals over sliding windows (0.3 s length with a 0.1 s step).
It then detects a spindle if the 4 features extracted from EEG exceed their respective threshold (1.25 μV2, 1.6 x STD, 1.3 x STD and 69%).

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

.. _Spindle_detection_A7_run:

Run it step by step
-------------------

The example detects the spindles of the channels ``EEG`` and ``EEG(sec)`` of the two NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, saved with their Snooz .tsv annotation files in ``E:/NSRR`` (see :ref:`first_analysis`), with the defaults of the tool.

**1. "Input Files"**

Start by opening your PSG files (.edf, .sts or .eeg). Click "Add files" or "Add folders". Each file gets the mark of the check of its annotation file, and "Annotation check" under the list sums it up (see :ref:`annotation_check`).

Select a file in "PSG files" to see its montages and its channels, check that its montage is ticked in "Montages", and tick its EEG channels in "Channels". Do it for each file. In the example, tick ``EEG`` and ``EEG(sec)``.

.. image:: ./Spindle_detector_A7/a7_input_files.png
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

.. image:: ./Spindle_detector_A7/a7_detection.png
   :width: 600
   :alt: The step Detection Settings with the spindle duration 0.5 to 2.5 s, the stages N2 and N3, the detection in the sleep cycles only, the REM periods excluded and Detect spindles
   :align: center

The thresholds of the detector, the sigma band and the group and name of the spindle events are in "A7 Settings", under "Detection Settings" in the steps column. The spindle events are added with the group ``spindle`` and the name ``a7``. The defaults work for a first run.

.. image:: ./Spindle_detector_A7/a7_settings.png
   :width: 600
   :alt: The page A7 Settings with the group spindle, the name a7, the sigma band 11 to 16 Hz and the four thresholds 1.25, 1.60, 1.30 and 69
   :align: center

**4. "Output Files"**

Select which reports to generate. The spindle events are added to the annotation files even when no report is chosen.

#. To get the cohort report, check "Detailed report for the cohort", click "Choose" and choose the .tsv file.
#. To get one file per recording with the characteristics of each spindle, check "Characteristics of each spindle".
#. Click "Run".

The number of hours and sleep cycles reported as separate columns in the cohort report are set in "Hours and Cycles", and the sleep cycles in "Sleep Cycles" (see `Settings and algorithm details`_).

In the example, check both and choose ``E:/NSRR/spindle_a7_cohort.tsv``.

.. image:: ./Spindle_detector_A7/a7_output_files.png
   :width: 600
   :alt: The step Output Files with the cohort report E:/NSRR/spindle_a7_cohort.tsv and the characteristics of each spindle checked
   :align: center

Results
-------

In the example, the run added 88 spindles to ``learn-nsrr01.tsv`` (50 on ``EEG``, 38 on ``EEG(sec)``) and 1614 to ``learn-nsrr02.tsv`` (840 on ``EEG``, 774 on ``EEG(sec)``), with the group ``spindle`` and the name ``a7``. It wrote the cohort report (4 rows) and two characteristics files.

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
   spindle  a7@@EEG(sec)  2905.1     0.8           ['EEG(sec)']
   spindle  a7@@EEG(sec)  3406.6     0.6           ['EEG(sec)']
   spindle  a7@@EEG(sec)  3475.4     0.6           ['EEG(sec)']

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

The file ``<name>_info.tsv``, written next to it, describes each column. See :ref:`spindle_A7_cohort_info_csv` for the variable definition. In the example, the first columns of the totals in N2 and N3 stage are as below. ``total_N2N3_valid_min`` is the valid (no artifact) duration (min) of the sleep period in N2 and N3 stage minus the REM periods if excluded, ``total_N2N3_density`` the spindle density (count/min) in N2 and N3 stage and ``total_N2N3_dom_freq_Hz`` the spindle dominant frequency (Hz) where spectral energy is maximum, as in the information file of the report.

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
     - 50
     - 0.19
     - 12.88
   * - learn-nsrr01
     - EEG(sec)
     - 257.5
     - 38
     - 0.15
     - 12.98
   * - learn-nsrr02
     - EEG
     - 274.5
     - 840
     - 3.06
     - 12.76
   * - learn-nsrr02
     - EEG(sec)
     - 274.5
     - 774
     - 2.82
     - 12.68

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

The file ``<name>_info.tsv`` of the folder describes each column. See :ref:`spindle_A7_characteristics_info_csv` for the variable definition. In the example, ``E:/NSRR/spindles_characteristics/learn-nsrr01_a7.tsv`` has 88 rows and ``learn-nsrr02_a7.tsv`` 1614 rows. ``stage`` is the sleep stage during which the spindle occurred (1=N1, 2=N2, 3=N3, 5=REM) and ``cycle`` the sleep cycle number (1-based), as in ``a7_info.tsv``.

.. code-block:: text

   group    name  start_sec  duration_sec  channels  stage  cycle  dom_freq_Hz  avg_freq_Hz  amp_pkpk_uV  peak_sec  amp_rms_uV  rms_dur_uVsec
   spindle  a7    2905.1     0.8           EEG(sec)  2      1      12.2         12.86        25.57        0.24      6.31        5.04
   spindle  a7    3406.6     0.6           EEG(sec)  2      1      12.4         12.5         20.3         0.41      5.93        3.56

**Report information**

.. toctree::
   Spindle_detector_A7/spindle_A7_characteristics_info_csv
   Spindle_detector_A7/spindle_A7_cohort_info_csv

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

The new spindle events replace the events with the same group and name in the annotation file. Change the group or the name in "A7 Settings" to keep the results of each run.

**Many more spindles in a recording than in another**

The thresholds of the relative sigma power and of the sigma covariance are z-scores computed on each recording. Select the artifacts in "Non valid events" and look at the spindles in the recording. In the example, ``learn-nsrr02`` has 3.1 spindles per minute on ``EEG`` and ``learn-nsrr01`` 0.2.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Detection Settings**

| **"Spindle duration"**: "Minimum duration" (default 0.5 s) and "Maximum duration" (default 2.5 s). Shorter and longer spindles are discarded.
| **"Sleep stages"**: N1, N2, N3 and R (default N2 and N3). R is not available when "Exclude REM periods" is checked, and the opposite.
| **"Sleep cycles"**: "Detection in sleep cycles only" (default checked), "Exclude REM periods" (default checked) and "Exclude NREM periods" (default not checked).
| **"Detections and/or analyses"**: "Detect spindles" (default) or "Analyze the spindles already detected". The second choice does not detect spindles. It analyzes the spindles previously detected and saved in the annotation file, with the event group and name defined in "A7 Settings", and does not change the annotation files.

**A7 Settings**

This configuration page allows you to define a custom frequency band for spindle detection (e.g., a custom sigma band).

By default, the sigma band is defined as **11-16 Hz**.

| **"Spindle events"**: "Group" (default ``spindle``) and "Name" (default ``a7``) of the spindle events.
| **"Thresholds"**: "Absolute sigma power (mean square)" (default 1.25 µV²), "Relative sigma power (PSD)" (default 1.60 × STD), "Sigma covariance" (default 1.30 × STD) and "Sigma correlation" (default 69 %). A spindle is detected when the four features exceed their thresholds.

The features calculated for spindle detection are as follows:
   | **Absolute Sigma Power**:
   |  log10(mean squared sigma power)
   | **Relative Sigma Power**:
   |  z-score(log10(PSD: sigma-band Hz / PSD: 4.5-30 Hz))
   | **Sigma Covariance**:
   |  z-score(log10(cov(EEG: 0.3-30 Hz, EEG: sigma-band Hz)))
   | **Sigma Correlation**:
   |  cov(EEG: 0.3-30 Hz, EEG: sigma-band Hz) / (std(EEG: 0.3-30 Hz) * std(EEG: sigma-band Hz))

.. warning::

   The spindle detection thresholds are preset and validated specifically for the sigma frequency band of 11-16 Hz.
   If you change the frequency band from these default values, you must define new thresholds to ensure accurate spindle detection.

**Filtering Information**

Before spindle detection, the EEG signal is band-pass filtered to 0.3-30 Hz (10th order, but halved before the forward/backward pass) and downsampled to 100 Hz as preprocessing steps.
During feature extraction, the EEG signal is further band-pass filtered in the sigma band (default: 11-16 Hz) with a 20th-order filter.

The filters used in both cases are Butterworth designs implemented in second-order sections (SOS) and applied with bidirectional zero-phase filtering.
This approach preserves the desired magnitude response while eliminating phase distortion.

**Bandpass filter parameters**

- Type : IIR bandpass
- Family : Butterworth
- Form : second-order sections (SOS)
- Application : bidirectional zero-phase filtering (filtfilt)

**Hours and Cycles**

"Maximum number of sleep cycles" (default 6) and "Maximum number of hours" (default 9) of the cohort report, on the page "Hours and Cycles" under "Output Files" in the steps column. The cycles and the hours after these numbers are not reported.

**Sleep Cycles**

| **Common settings**
| Define the sleep cycles criteria for your study, in "Sleep Cycles" under "A7 Detector" in the steps column.
| For more information, see :ref:`Sleep_Cycles_definition`.

**The modules**

The process of the tool reads the recordings with :ref:`module_psgreader`, delimits the sleep cycles with :ref:`module_sleepcyclesdelimiter` and selects the epochs of the chosen stages with :ref:`module_sleepstageevents`. The signals are filtered by :ref:`module_filtersignal` and resampled by :ref:`module_resample`, the non valid events are reset by :ref:`module_resetsignalartefact`, and the spindles are detected by :ref:`module_spindledetectora7`. :ref:`module_discardevents` keeps the spindles of the chosen duration, :ref:`module_spindlesdetails` writes the reports and :ref:`module_psgwriter` writes the events in the annotation files.

References
----------

[1] Iber, C., Ancoli-Israel, S., Chesson, A. L., Jr., & Quan, S. F. (2007). *The AASM manual for the scoring of sleep and associated events: Rules, terminology and technical specifications*. American Academy of Sleep Medicine.

[2] Lacourse, K., Delfrate, J., Beaudry, J., Peppard, P., & Warby, S. C. (2019). A sleep spindle detection algorithm that emulates human expert spindle scoring. *Journal of Neuroscience Methods*, *316*, 3–11. https://doi.org/10.1016/j.jneumeth.2018.08.014

Version history
---------------

* v2.1.0: Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v3.5.0: Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Added support for a user-defined sigma band.
    - Refactored the output report to distinguish between elapsed clock time and sleep-stage time.
    - Added new variables representing the combined N2 + N3 stages.
    - Added support for discarding events occurring during non-specific channel artifacts.
    - Fixed the reporting of events starting at sleep-stage transitions.
    - Improved path, filename, and extension handling for the sleep cycle warning log file.

* v3.6.0: Distributed with CEAMS package version 7.4.0 — Snooz 1.0.0
    - Added an error-handling workflow for loading PSG files from workspaces and displaying failed files in the UI.
    - Added an error-handling workflow for duplicated sleep stages.

* v3.9.2: Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Updated spindle characteristics files so that sleep cycle numbering starts at 1 instead of 0.
    - Added the Spindle RMS-Duration product and the duration from onset to maximum peak-to-peak amplitude to the spindle characteristics report.
    - Added the RMS Spindle Activity Index and the average duration from onset to peak to the cohort report.
    - Added the per-event characteristics dictionary file for the spindle characteristics report.
    - Ensured that the multilingual PSG header reader uses UTF-8 encoding to generate valid UTF-8 reports.
    - Cleaned up the introduction picture.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v3.9.4: Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool, including those shared with other tools (Sleep Cycles, Input Files, Non valid events), with a new illustration of a spindle. The references are in APA style, with a DOI link.
    - Fixed the Detection Settings page, which referred to the Martin settings instead of the A7 settings.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - “Select all” and “Reset all files” in the “Non valid events” step are faster with many files. With no file selected, the search and “Select all” act on the events of all the files, and the search ignores the case.
    - The “Input Files” step checks the annotations of each file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error, instead of the question about missing annotation files and the table of sleep stage warnings. See :ref:`annotation_check`.

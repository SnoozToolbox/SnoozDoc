.. _Oxygen_saturation_report:

=========================
Report Oxygen Saturation
=========================

What it does and what you get
-----------------------------

A tool to analyze oxygen saturation, detect oxygen desaturations, and export the :ref:`Oxygen_saturation_report_csv`.

The desaturation detector is inspired by ABOSA v1.2.2 [1], a freely available automatic oxygen saturation analysis software.
For more information on the desaturation detection algorithm implemented in Snooz, see :ref:`Oxygen_desaturation_detector`.

The tool gives

* the cohort oxygen saturation report (.tsv file), one line per recording (see `Results`_);
* optionally, the detected desaturation, recovery and artifact events in the annotation file, and, for each recording, the characteristics of the events and the graph of the oxygen saturation.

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

Sleep staging is essential because oxygen saturation metrics are particularly relevant during the sleep period (SP).
The SP is defined as the duration (in minutes) from the first epoch scored as sleep (N1, N2, N3, or R) to the final awakening, including the last epoch scored as sleep.

**Channels**

One oxygen channel per recording (such as SpO2 or OSAT).

**Artifacts**

.. warning::

    The detector includes basic automatic artifact detection (limited to obvious artifacts). For more detail see :ref:`Oxygen_artifact_detection`.
    Manual annotation of subtle artifacts is recommended prior to analysis.
    The :ref:`Oximeter` viewer can be used to mark the invalid section.

.. _Oxygen_saturation_report_run:

Run it step by step
-------------------

The example analyzes the oxygen channel ``SaO2`` of the two NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, saved with their Snooz .tsv annotation files in ``E:/NSRR`` (see :ref:`first_analysis`), with the defaults of the tool. It saves the cohort report and the files of each recording.

**1. "Input Files"**

Click "Add files" or "Add folders". Each file gets the mark of the check of its annotation file, and "Annotation check" under the list sums it up (see :ref:`annotation_check`).

Select a file in "PSG files" to see its montages and its channels, check that its montage is ticked in "Montages", and tick its oxygen channel in "Channels". Do it for each file. In the example, tick ``SaO2``.

.. image:: ./Oxygen_saturation_report/oxy_input_files.png
   :width: 600
   :alt: The step Input Files with the two NSRR recordings and the channel SaO2 ticked
   :align: center

**2. "Non valid sections"**

The user must select any annotations to be excluded from the oxygen saturation analysis.
Invalid sections can be identified by the user using the :ref:`Oximeter` viewer.
Major artifacts should be automatically excluded see :ref:`Oxygen_artifact_detection` for more details.

In the example, nothing is selected.

**3. "Detection Settings"**

The user must define the oxygen desaturation criteria, in "Desaturation criteria", including:

- the oxygen drop threshold (3 % or 4%), "Oxygen level drop", default 3%
- the minimum desaturation duration (10 s or 5 s), "Minimum desaturation duration", default 5 s
- the maximum desaturation duration (180 s or 20 s), "Maximum desaturation duration", default 180 s

In brackets, next to each value, where the value comes from, ABOSA [1] or the CEAMS. The recovery that follows a desaturation is detected with fixed criteria (see `Settings and algorithm details`_).

In the example, keep the defaults.

.. image:: ./Oxygen_saturation_report/oxy_detection.png
   :width: 600
   :alt: The card Desaturation criteria of the step Detection Settings with the drop 3%, the maximum duration 180 s and the minimum duration 5 s
   :align: center

**4. "Output Files"**

#. In "Cohort oxygen saturation report", click "Browse" and choose the .tsv file of the report. The user specifies the file location to save the Cohort Oxygen Saturation Report.
#. Optionally, check "Write the detected events in the annotation file".
#. Optionally, in "Folder of the files of each recording", click "Browse" and choose the folder of the files of each recording.
#. Click "Run".

.. warning::

    Each recording is saved as one line in the cohort report, with new recordings appended to the existing file.

The number of sleep cycles reported is set in "Hours and Cycles" (see `Settings and algorithm details`_).

In the example, choose ``E:/NSRR/oxy_cohort.tsv`` and the folder ``E:/NSRR/oxy_files``.

.. image:: ./Oxygen_saturation_report/oxy_output.png
   :width: 600
   :alt: The step Output Files with the cohort report E:/NSRR/oxy_cohort.tsv and the folder E:/NSRR/oxy_files
   :align: center

Results
-------

In the example, the run took a few seconds. It wrote the cohort report ``E:/NSRR/oxy_cohort.tsv`` (2 lines, 219 columns) with its information file ``oxy_cohort_info.tsv``, and, in ``E:/NSRR/oxy_files``, the characteristics of the events and the graph of each recording. It detected 191 desaturations and 132 recoveries in ``learn-nsrr01`` and 153 desaturations and 100 recoveries in ``learn-nsrr02``.

**Cohort Saturation Report**

The Oxygen Saturation Report for the cohort contains two main categories of metrics:

1. **Oxygen saturation variables** : minimum, maximum, and average oxygen saturation per recording, computed for:

- the full sleep period
- sleep halves and thirds
- individual sleep cycles
- sleep stages

2. **Oxygen desaturation variables** :

- oxygen desaturation index (ODI, events per sleep hour)
- desaturation severity (sum of areas under desaturation events, in percent·sec, over the sleep period)
- percentage of sleep time spent in desaturation
- average and median desaturation characteristics (duration, area, slope, drop)

3. **Oxygen recovery variables**

Recovery index, recovery severity, percentage of sleep time spent in recovery and the average and median recovery characteristics.

The **Total Severity** corresponds to the sum of the individual desaturation and recovery areas in percent*sec over the valid sleep period (sec).

All variables are computed for the total sleep period.

The file ``<name>_info.tsv``, written next to the report, describes each column. See :ref:`Oxygen_saturation_report_csv` for the variable definition. In the example, the first columns of the totals are as below. ``sleep_period_min`` is the sleep period (min), ``total_valid_min`` the valid (no invalid section) duration for oxygen saturation analysis (min) during the sleep period, ``total_saturation_avg`` and ``total_saturation_min`` the average and minimum value of the oxygen saturation (%) during the valid sleep period, ``desat_count`` the number of oxygen desaturation and ``desat_ODI`` the Oxygen Desaturation Index (ODI), number of desaturations per hour during the valid sleep period, as in the information file of the report.

.. list-table::
   :widths: 20 12 15 15 15 15 12 12
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - filename
     - chan_label
     - sleep_period_min
     - total_valid_min
     - total_saturation_avg
     - total_saturation_min
     - desat_count
     - desat_ODI
   * - learn-nsrr01
     - SaO2
     - 510.5
     - 509.15
     - 95.41
     - 79.10
     - 191
     - 22.51
   * - learn-nsrr02
     - SaO2
     - 430.0
     - 427.00
     - 96.12
     - 77.15
     - 153
     - 21.50

**Optional outputs**

The detected desaturation and recovery events and the detected artifacts (group SpO2, names desat_SpO2, recovery_SpO2 and art_SpO2) can be saved in the annotation file associated with the recording, for review.

The user can select an output directory to save the following outputs for each recording :

- A desaturation characteristics report (``<PSG filename>_oxygen_saturation_events.tsv``), including:

   - start time (s)
   - duration (s)
   - slope (%/s)
   - depth (%)
   - area (%*s)

- The oxygen saturation graph, including invalid sections (``<PSG filename>_oxygen_saturation_graph0.pdf``).

.. warning::

    For discontinuous recordings, the oxygen saturation graph is generated for each continuous recording session separately.

In the example, ``learn-nsrr01_oxygen_saturation_events.tsv`` lists the 191 desaturations and the 132 recoveries of ``learn-nsrr01``, one per row, with the columns ``group``, ``name``, ``start_sec``, ``duration_sec``, ``channels``, ``slope``, ``depth`` and ``area_percent_sec``.

.. code-block:: text

   group  name        start_sec  duration_sec  channels  slope   depth  area_percent_sec
   SpO2   desat_SpO2  1621.0     15.0          SaO2      -0.202  3.03   17.19
   SpO2   desat_SpO2  1643.0     7.0           SaO2      -0.432  3.03   3.13

**Report information**

.. toctree::
   Oxygen_saturation_report/Oxygen_saturation_report_csv

Troubleshooting
---------------

**A file has a red or amber mark in "Input Files"**

The check of its annotation file found a problem to fix (red) or a note (amber). Point at the file to read what was found and what to do (see :ref:`annotation_check`).

**The report has more lines than expected**

New recordings are appended to the cohort report at each run. Choose a new file in "Output Files" for a new analysis.

**The events are in the annotation file although "Write the detected events in the annotation file" is not checked**

In this version, the desaturation, recovery and artifact events (group SpO2) are written in the annotation file at each run, whether the box is checked or not. Run the tool on copies of the annotation files to keep them unchanged.

**No file of each recording is written**

The characteristics of the events and the graph are written only when a folder is chosen in "Folder of the files of each recording".

**Too many or too few desaturations**

Change the "Oxygen level drop" or the durations in "Detection Settings", and mark the subtle artifacts with the :ref:`Oximeter` viewer, then select them in "Non valid sections".

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**The desaturation and its recovery**

The oximeter measures the percentage of oxygen in the blood. A desaturation is a drop of the oxygen level (%) during a time (s), as shown in Figure 1. The recovery that follows it is detected with fixed criteria, inspired by ABOSA [1].

.. image:: ./Oxygen_saturation_report/oxy_figure.png
   :width: 600
   :alt: A simulated oxygen saturation signal with a desaturation from its maximum to its minimum, its drop of 3 or 4% and its duration, then its recovery, as drawn in Detection Settings
   :align: center
.. rst-class:: center-caption

**Figure 1:** Simulated oxygen saturation: a desaturation, from its maximum to its minimum, with its drop and its duration, then its recovery.

Recovery criteria (fixed)

- minimum duration 3 s
- maximum duration, the longer of 120 s and twice the desaturation before the recovery
- minimum amplitude 2%
- minimum slope 0.05 %/s

**Hours and Cycles**

"Maximum number of sleep cycles" (default 6) of the report, on the page "Hours and Cycles" under "Output Files" in the steps column. The cycles after this number are not reported. The number of hours is not used, the reports have no values per hour.

**Sleep Cycles**

| **Common settings**
| Define the sleep cycles criteria for your study, in "Sleep Cycles" under "Oxygen saturation" in the steps column.
| For more information, see :ref:`Sleep_Cycles_definition`.

**The modules**

The process of the tool reads the recordings with :ref:`module_psgreader`, delimits the sleep cycles with :ref:`module_sleepcyclesdelimiter`, sets the non valid sections to NaN with :ref:`module_resetsignalartefact`, detects the desaturations and the recoveries and writes the reports with :ref:`module_oxygendesatdetector`, and writes the events in the annotation files with :ref:`module_psgwriter`.

.. _Oxygen_desaturation_detector:

Desaturation events detector
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The desaturation events are detected based on the following diagram, inspired by ABOSA [1]:

.. image:: ./Oxygen_saturation_report/snooz_beta300_Oxy_desaturation_detector.drawio.png
   :width: 700
   :alt: The diagram of the desaturation events detector, from the cleaned SpO2 signal to the desaturation events

**Diagram block descriptions**

The following list summarizes each block shown in the desaturation detector diagram.
This format is intended for detailed descriptions.

#. **Input: Cleaned SpO2 signal**

   Start from a cleaned oxygen saturation signal after artifact rejection and invalid-section handling.  
   Artifact samples are identified as values outside the 50-100% range, NaN values, or rapid transitions detected from the squared high-pass filtered signal (threshold > 30). 
   For artifact detection, a Butterworth high-pass filter is applied with forward-backward filtfilt (zero phase): the nominal cutoff is 1 Hz, but it is adaptively limited for low sampling rates using cutoff_freq = min(1.0, fs_chan / 3.0) to keep the filter valid and stable. 
   Using an order-4 design with filtfilt gives an effective 8th-order response. Adjacent artifact samples are grouped and expanded by 1 s on each side. Short artifacts (<= 5 s) are linearly interpolated, unless the interpolation slope exceeds sqrt(30) (~5.5 %/s), in which case the segment is kept as artifact (NaN). Long artifacts (> 5 s) are replaced with NaN.


#. **Low-pass filter (0.1 Hz)**

   The raw SpO₂ signal is low-pass filtered at 0.1 Hz using a 2nd-order Butterworth filter applied forward-backward with `filtfilt` for zero-phase distortion,  
   resulting in an effective 4th-order response. This extracts the slow trend used to detect local minima and maxima.

#. **High-pass filter (0.1 Hz)**

   The low-pass filtered SpO₂ signal is high-pass filtered at 0.1 Hz using a 2nd-order Butterworth filter applied forward-backward with `filtfilt` for zero-phase distortion,  
   resulting in an effective 4th-order response. This emphasizes dynamic signal changes used to refine event onsets.

#. **Rounding and derivative**

   The low-pass filtered SpO₂ is rounded to whole percent values and its time derivative is computed (scaled by the sampling rate) to estimate per-second changes,  
   so that near-zero slopes correspond to plateaus.

#. **Detect Lmin candidates**

   Candidate local minima are identified on the low-pass filtered signal (minimum peak distance = 5 s, peak prominence = 1 %) as potential desaturation nadirs.  
   Each minimum's position is refined on the raw SpO₂ signal by searching for the minimum within a 5-second window centered on the low-pass minimum.

#. **Detect Lmax candidates**

   Candidate local maxima are identified on the low-pass filtered signal (minimum peak distance = 5 s, peak prominence = 1 %) as potential pre-desaturation baselines.  
   Each maximum's position is refined on the raw SpO₂ signal by searching for the maximum within a 5-second window centered on the low-pass maximum.

#. **Pair Lmax-Lmin**

   Local maxima without a corresponding local minimum are discarded. Each potential Lmax–Lmin pair cannot exceed 180 s in duration, and the minimum Lmax–Lmin drop must meet the user-defined threshold (3 % or 4 %).

#. **Adjust Lmax to the right for fall rate**

   The squared high-pass filtered SpO₂ signal is used to identify “activity” peaks. 
   Each candidate Lmax is iteratively advanced to successive activity peaks occurring before Lmin, 
   with shifts accepted only if the fall rate between the current Lmax and the candidate peak is greater than or equal to -0.05 %/s.

#. **Adjust Lmax and Lmin for plateau**

   The rounded low-pass SpO₂ trend and its derivative are used to identify plateaus between the currently adjusted Lmax and Lmin.
   A plateau is defined as a contiguous region between two “edges” where the rounded signal changes value (i.e., where the signal derivative is nonzero) and with a duration of at least 20 s.
   Event endpoints are adjusted to maximize desaturation depth: if the larger drop occurs before the plateau, Lmin is shifted to the start of the plateau; otherwise, Lmax is shifted to the end of the plateau.
   This procedure is iteratively repeated to accommodate multiple plateaus within the same candidate desaturation event.

#. **Re-adjust Lmax right for fall rate**

   The right-shift correction on Lmax is re-applied after plateau handling to ensure fall-rate constraints remain valid.

#. **Correct peaks on raw signal**

   Event boundaries are refined within a 2-second window on the raw SpO₂ signal for final measurement accuracy.

#. **Validate event**

   Events are retained only if they satisfy all of the following criteria:
   
   - Drop ≥ 3 % or 4 % (user-defined threshold)
   - Duration ≥ 5 s or 10 s
   - Average fall rate of the event between −4 %/s and −0.05 %/s
   - Fall rate in any 1-second sliding window is always greater than −6 %/s

#. **Resolve overlaps**

   Events overlapping with artifacts are excluded. Overlapping candidate events are resolved by keeping the event with the steepest fall rate.

#. **Output: Desaturation events**

   Final accepted desaturation events are exported for reporting. Each event includes the following variables:
   
   - group: text label "SpO2"
   - name: text label "desat_SpO2"
   - start_sec: event start time in seconds
   - duration_sec: event duration in seconds
   - channels: channels involved in the event (left empty)
   - slope: slope of the event (%/s)
   - depth: depth of the event (%)
   - area: area of the event (%·s)

.. _Oxygen_recovery_detector:

Recovery events detector
^^^^^^^^^^^^^^^^^^^^^^^^

The recovery events are detected based on the following diagram, inspired by ABOSA [1]:

.. image:: ./Oxygen_saturation_report/snooz_beta300_Oxy_recovery_detector.drawio.png
   :width: 500
   :alt: The diagram of the recovery events detector, from the cleaned SpO2 signal to the recovery events

**Diagram block descriptions**

The following list summarizes each block shown in the recovery detector diagram.
This format is intended for detailed descriptions.

#. **Input: Cleaned SpO2 signal**

   Start from a cleaned oxygen saturation signal after artifact rejection and invalid-section handling.  
   Artifact samples are identified as values outside the 50-100% range, NaN values, or rapid transitions detected from the squared high-pass filtered signal (threshold > 30). 
   For artifact detection, a Butterworth high-pass filter is applied with forward-backward filtfilt (zero phase): the nominal cutoff is 1 Hz, but it is adaptively limited for low sampling rates using cutoff_freq = min(1.0, fs_chan / 3.0) to keep the filter valid and stable. 
   Using an order-4 design with filtfilt gives an effective 8th-order response. Adjacent artifact samples are grouped and expanded by 1 s on each side. Short artifacts (<= 5 s) are linearly interpolated, unless the interpolation slope exceeds sqrt(30) (~5.5 %/s), in which case the segment is kept as artifact (NaN). Long artifacts (> 5 s) are replaced with NaN.

#. **Low-pass filter (0.1 Hz)**

   The raw SpO₂ signal is low-pass filtered at 0.1 Hz using a 2nd-order Butterworth filter applied forward-backward with `filtfilt` for zero-phase distortion,  
   resulting in an effective 4th-order response. This extracts the slow trend used to detect local maxima.

#. **Rounding and derivative**

   The low-pass filtered SpO₂ is rounded to whole percent values and its time derivative is computed (scaled by the sampling rate) to estimate per-second changes,  
   so that near-zero slopes correspond to plateaus.

#. **Detect Lmax candidates**

   Candidate local maxima are identified on the low-pass filtered signal (minimum peak distance = 5 s, peak prominence = 1 %) as potential recovery baselines.  
   Each maximum's position is refined on the raw SpO₂ signal by searching for the maximum within a 5-second window centered on the low-pass maximum.

#. **Pair desaturation end with Lmax**

   Each desaturation event end is paired with the next candidate Lmax.

#. **Adjust Lmax backward**

   Move recovery end (Lmax) backward just after the last derivative change.

#. **Correct peaks on raw signal**

   Event boundaries are refined within a 2-second window on the raw SpO₂ signal for final measurement accuracy.

#. **Validate event**

   Events are retained only if they satisfy all of the following criteria:
   
   - Rise ≥ 2 %
   - Duration ≥ 3 s and ≤ of the max between 120 s and 2 x the desaturation duration
   - Average rise rate ≥ 0.05 %/s

#. **Resolve overlaps**

   Events overlapping with artifacts are excluded. Resolve overlapping recovery events by keeping the one with the highest positive recovery slope.

#. **Output: Recovery events**

   Final accepted recovery events are exported for reporting. Each event includes the following variables:
   
   - group: text label "SpO2"
   - name: text label "recovery_SpO2"
   - start_sec: event start time in seconds
   - duration_sec: event duration in seconds
   - channels: channels involved in the event (left empty)
   - slope: slope of the event (%/s)
   - rise: rise of the event (%)
   - area: area of the event (%·s)


.. _Oxygen_artifact_detection:

Oxygen artifact detector
^^^^^^^^^^^^^^^^^^^^^^^^

Major artifacts are automatically identified using a combination of signal quality criteria. 
The algorithm detects abrupt signal fluctuations after high-pass filtering, 
as well as physiologically implausible oxygen saturation values (<50% or >100%). 
Adjacent artifact samples are merged into continuous artifact segments and extended by a 1-s safety margin. 
Short artifacts (≤5 s) are linearly interpolated, 
whereas longer artifact periods are preserved and excluded from subsequent oxygen desaturation and recovery event detection.

References
----------

[1] Karhu, T., Leppänen, T., Töyräs, J., Oksenberg, A., Myllymaa, S., & Nikkonen, S. (2022). ABOSA – Freely available automatic blood oxygen saturation signal analysis software: Structure and validation. *Computer Methods and Programs in Biomedicine*, *226*, Article 107120. https://doi.org/10.1016/j.cmpb.2022.107120

Version history
---------------

* v2.1.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.8.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - The desaturation/recovery detector was updated to be inspired by ABOSA [1].
    - Desaturation severity was added to the report.
    - Automatic artifact detection was adapted for low sampling rates (e.g., 1 Hz).
    - Improved path, filename, and extension handling for sleep cycle warning log file.
    - Improved saturation plotting for non-integer sampling rates.
    - Improved stage statistics calculation processing.

* v2.9.0 : Distributed with CEAMS package version 7.4.0 — Snooz 1.0.0
    - Added error handling workflow for PSG loading from workspaces and display failed files in the UI.
    - Added error handling workflow for duplicated sleep stages.
    - Removed the obsolete 'signal_squared' debug signal.

* v2.11.0 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Ensured the multilingual PSG header reader uses UTF-8 encoding to generate valid UTF-8 reports.
    - Made annotations, including artifact, desat and recovery, now channel specific.
    - Fixed parts of the introduction text that kept their own font and a white background.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.11.2 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool, including those shared with other tools (Sleep Cycles, Input Files, Non valid sections), with a new illustration of a desaturation. The reference is in APA style, with a DOI link.
    - Corrected the Output Files page: the events written in the annotation file also include the artefacts detected (art_SpO2).
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - “Select all” and “Reset all files” in the “Non valid sections” step are faster with many files. With no file selected, the search and “Select all” act on the events of all the files, and the search ignores the case.
    - The “Input Files” step checks the annotations of each file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error, instead of the question about missing annotation files and the table of sleep stage warnings. See :ref:`annotation_check`.

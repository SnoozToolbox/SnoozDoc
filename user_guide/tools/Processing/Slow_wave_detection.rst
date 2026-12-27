.. _Slow_wave_detection:

===============================
Detect Slow Waves
===============================

What it does and what you get
-----------------------------

This tool detects slow waves, on specific sleep stages, with the algorithms inspired from (Bouchard et al. 2021) [1]

The detection criteria are editable, but below are the default ones, along with a schematic of a typical slow wave signal to help the user understand the slow wave characteristics included in the output report (see `Settings and algorithm details`_ and Figure 1).

The tool gives

* the slow wave events detected, added into the annotation file (.tsv, .STS or .ent), one event per slow wave and channel;
* optionally, three additional output reports, the slow wave characteristics by event level, the sleep stages and the slow wave characteristics averaged by subject level (see `Results`_).

.. note::
   
   The Three outputs are needed for the slow wave classifier (see :ref:`Slow_wave_classifier`).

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

The slow waves are detected in the sleep stages chosen in "Detection Criteria". For recordings without sleep stages, choose "Unscored" to detect the slow waves on the whole recording. The "Input Files" step checks the annotation file of each file (see :ref:`annotation_check`).

**Channels**

One or more EEG channels per recording. Each selected channel is analyzed on its own.

**Artifacts**

To exclude the artifacts from the detection, they must be previously detected and saved in the annotation file, for example with :ref:`Artifact_Detection`. They are selected in "Non valid events".

.. _Slow_wave_detection_run:

Run it step by step
-------------------

The example detects the slow waves of the channels ``EEG`` and ``EEG(sec)`` of the two NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, saved with their Snooz .tsv annotation files in ``E:/NSRR`` (see :ref:`first_analysis`), with the defaults of the tool.

**1. "Input Files"**

Start by opening your PSG files (.edf, .sts or .eeg). Click "Add files" or "Add folders". Each file gets the mark of the check of its annotation file, and "Annotation check" under the list sums it up (see :ref:`annotation_check`).

Select a file in "PSG files" to see its montages and its channels, check that its montage is ticked in "Montages", and tick its EEG channels in "Channels". Do it for each file. In the example, tick ``EEG`` and ``EEG(sec)``.

.. image:: ./Slow_Wave_detector/sw_input_files.png
   :width: 600
   :alt: The step Input Files with the two NSRR recordings and the channels EEG and EEG(sec) ticked
   :align: center

**2. "Non valid events"**

Select events to disable the slow wave detection. The signal of the selected events is set to zero before the detection, and a slow wave that overlaps a selected event is discarded.

.. warning::

   Artefacts must be previously detected and saved in the annotation file.

In the example, nothing is selected.

**3. "Detection Criteria"**

Choose the criteria to detect slow wave and select the sleep stages you want to detect slow wave in.

#. In "Slow wave events", the group and name of the slow wave events (``slow_wave`` and ``sw_carrier`` by default).
#. In "Recording scope", "Sleep stages" with the stages (N2 and N3 by default) and "Exclude REM periods" ("Yes" by default), or "Unscored" for the whole recording, when it has no sleep stages.
#. In "Slow wave criteria", "Carrier" (the default criteria, not editable) or "Personalized settings" to edit the criteria.

In the example, keep the defaults.

.. image:: ./Slow_Wave_detector/sw_criteria.png
   :width: 600
   :alt: The step Detection Criteria with the group slow_wave, the name sw_carrier, the stages N2 and N3, the REM periods excluded and the Carrier criteria
   :align: center

**4. "Output Files"**

Select which reports to generate. The slow wave events are added to the annotation files even when no report is chosen.

#. To get the cohort report, check "Detailed report for the cohort", click "Choose" and choose the .tsv file.
#. To get one file per recording with the characteristics of each slow wave, check "Characteristics of each slow wave". When both are checked, the sleep stages are also saved.
#. Click "Run".

The number of hours and sleep cycles reported as separate columns in the cohort report are set in "Hours and Cycles", and the sleep cycles in "Sleep Cycles" (see `Settings and algorithm details`_).

In the example, check both and choose ``E:/NSRR/slow_wave_cohort.tsv``.

.. image:: ./Slow_Wave_detector/sw_output_files.png
   :width: 600
   :alt: The step Output Files with the cohort report E:/NSRR/slow_wave_cohort.tsv and the characteristics of each slow wave checked
   :align: center

Results
-------

In the example, the run added 160 slow waves to ``learn-nsrr01.tsv`` (93 on ``EEG``, 67 on ``EEG(sec)``) and 1426 to ``learn-nsrr02.tsv`` (740 on ``EEG``, 686 on ``EEG(sec)``), with the group ``slow_wave`` and the name ``sw_carrier``. It wrote the cohort report (4 rows), two characteristics files and two sleep stage files.

**The annotation files**

The slow wave events detected are added into the annotation file (.tsv, .STS or .ent). The slow waves of an earlier run with the same group and name are replaced.

The event information is :

   * **group** : the group of the event.
   * **name** : the name of the event.
   * **start_sec** : the onset of the event in seconds (time elapsed from the lights off).
   * **duration_sec** : The duration of the event in seconds.
   * **channels** : The list of channels on which the events occurs.

In a Snooz .tsv annotation file, the name ends with ``@@`` and the channel of the event, for EDFbrowser (see :ref:`EDFbrowser_compatibility`).

.. code-block:: text

   group      name                  start_sec  duration_sec  channels
   slow_wave  sw_carrier@@EEG       3501.672   0.68          ['EEG']
   slow_wave  sw_carrier@@EEG(sec)  3648.104   0.832         ['EEG(sec)']
   slow_wave  sw_carrier@@EEG       3648.12    0.752         ['EEG']

**1. Slow wave characteristics by event level**

Files with the signal characteristic of each slow wave event. One file per recording, one row per event, named ``<recording>_<name>.tsv``. Files are saved in a new folder named "slow_wave_characteristics" at the cohort report level. Without cohort report, the file is saved in the same folder as the PSG file.

The characteristics included are : 

   * Total wave duration (s): corresponds to T on Figure 1
   * Frequency (Hz): inverse of total duration (1/T on Figure 1)
   * Peak-to-peak amplitude (µV): corresponds to H to D on Figure 1
   * Negative peak amplitude (µV): corresponds to H on Figure 1
   * Negative half-wave duration (s): duration of negative portion
   * Negative peak occurrence (s): time from wave onset to negative peak
   * Positive half-wave duration (s): duration of positive portion
   * Positive peak occurrence (s): time from wave onset to positive peak
   * Slopes (µV/s)
      - Slope to negative peak (µV/s): from zero-crossing to negative peak
      - Slope from positive peak (µV/s): from positive peak to zero-crossing
      - Transition slope (µV/s): from negative peak to positive peak
   * Transition frequency (Hz): inverse of twice the peak-to-peak interval [1/(2*tau) on Figure 1]

The file ``<name>_info.tsv`` of the folder describes each column. See :ref:`slow_wave_characteristics_info_csv` for the variable definition. In the example, ``E:/NSRR/slow_wave_characteristics/learn-nsrr01_sw_carrier.tsv`` has 160 rows and ``learn-nsrr02_sw_carrier.tsv`` 1426 rows. ``stage`` is the sleep stage during which the slow wave occurred (1=N1, 2=N2, 3=N3, 5=REM, 9=Unscored), as in ``sw_carrier_info.tsv``.

.. code-block:: text

   group      name        cycle  stage  start_sec  duration_sec  pkpk_amp_uV  freq_Hz  neg_amp_uV  ...  trans_freq_Hz  channels
   slow_wave  sw_carrier  1      2      3501.672   0.68          82.6         1.47     -42.57      ...  1.18           EEG
   slow_wave  sw_carrier  1      2      3648.104   0.832         123.7        1.2      -79.2       ...  1.69           EEG(sec)

**2. Sleep stages**

Files with the sleep stages selected for detection (useful to compute the slow wave density per division of the night). One file per recording, one row per sleep stage. Not written for recordings without sleep stages. They are saved in a new folder named "slow_wave_sleep_stages" at the cohort report level, when both files are exported. In the example, ``learn-nsrr01_sw_carrier_stages.tsv`` has 515 epochs and ``learn-nsrr02_sw_carrier_stages.tsv`` 549.

**3. Slow wave characteristics averaged by subject level**

A file with the slow wave characteristics averaged per subject (the file chosen in "Output Files"). One file for the cohort, one row per recording and channel. The slow wave details are appended at the end of the cohort report if it exists.

The characteristics included are : 

* slow wave count
* slow wave density (slow waves per minute)
* the average slow wave characteristics listed above
   - total (all selected stages)
   - per sleep stage
   - per sleep cycle
   - per clock hour
   - per hour spent in each sleep stage

The file ``<name>_info.tsv``, written next to it, describes each column. See :ref:`slow_wave_cohort_info_csv` for the variable definition. In the example, the first columns of the totals in N2 and N3 stage are as below. ``total_N2N3_sw_density`` is the slow wave density (count/min) in N2 and N3 stage and ``total_N2N3_pkpk_amp_uV`` the average slow wave peak-to-peak amplitude (uV) in N2 and N3 stage, as in the information file of the report.

.. list-table::
   :widths: 25 20 20 20 20 20
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - filename
     - chan_label
     - total_N2N3_valid_min
     - total_N2N3_sw_count
     - total_N2N3_sw_density
     - total_N2N3_pkpk_amp_uV
   * - learn-nsrr01
     - EEG
     - 257.5
     - 93
     - 0.36
     - 100.32
   * - learn-nsrr01
     - EEG(sec)
     - 257.5
     - 67
     - 0.26
     - 100.61
   * - learn-nsrr02
     - EEG
     - 274.5
     - 740
     - 2.70
     - 95.5
   * - learn-nsrr02
     - EEG(sec)
     - 274.5
     - 686
     - 2.50
     - 95.82

**Report information**

.. toctree::
   Slow_Wave_detector/slow_wave_characteristics_info_csv
   Slow_Wave_detector/slow_wave_cohort_info_csv

Troubleshooting
---------------

**A file has a red or amber mark in "Input Files"**

The check of its annotation file found a problem to fix (red) or a note (amber). Point at the file to read what was found and what to do (see :ref:`annotation_check`).

**The recordings have no sleep stages**

Choose "Unscored" in "Detection Criteria" to detect the slow waves on the whole recording. No sleep stage file is written for these recordings.

**No sleep stage file is written**

The sleep stages are saved when both "Detailed report for the cohort" and "Characteristics of each slow wave" are checked, for the recordings with sleep stages only.

**Slow waves of an earlier run are gone**

The new slow wave events replace the events with the same group and name in the annotation file. Change the group or the name in "Detection Criteria" to keep the results of each run.

**Too many or too few slow waves**

Choose "Personalized settings" in "Detection Criteria" and change the amplitudes or the durations. Select the artifacts in "Non valid events".

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Detection Criteria**

| **"Slow wave events"**: "Group" (default ``slow_wave``) and "Name" (default ``sw_carrier``). The detected slow waves are added to the annotation file with this group and name.
| **"Recording scope"**: "Sleep stages", with N1, N2, N3 and R (default N2 and N3) and "Exclude REM periods" ("Yes" or "No", default "Yes"), or "Unscored", the whole recording, when it has no sleep stages.
| **"Slow wave criteria"**: "Carrier" (default), the default criteria, not editable, or "Personalized settings", to edit the criteria below.

The criteria and their default values ("Carrier")

* "Band-pass filter" 0.16 to 4.00 Hz. The filter is applied before the detection.
* "Peak-to-peak amplitude (H to D)" 75 µV at least.
* "Negative amplitude (H)" 40 µV at least.
* "Duration of the negative part" 125 to 1500 ms.
* "Duration of the positive part" 0 to 1000 ms.

A wave is a slow wave when its amplitudes are above these values and the durations of its parts are within these ranges. "Age" and "Sex" are not available yet, the criteria do not change with the age or the sex. A slow wave longer than 4 s is discarded.

**The slow wave**

A slow wave goes from a zero crossing of the filtered EEG (positive to negative) to the next one [1].

* **H** : negative peak (hyperpolarization)
* **D** : positive peak (depolarization)
* **T** : duration of the wave; 1/T is its frequency
* **τ** : time from H to D; 1/(2τ) is the transition frequency

.. image:: ./Slow_Wave_detector/sw_figure.png
   :width: 400
   :alt: The phase of a slow wave, from -3π/2 to +π/2, with the negative peak H, the positive peak D, the duration T and the time τ from H to D, as drawn in Detection Criteria
   :align: center
.. rst-class:: center-caption

**Figure 1:** Phase of a slow wave [1]: the transition from H to D is highlighted.

**Filter Information**

The filter used in the Slow Wave detector is a Chebyshev type II design implemented in second-order-section (SOS) form and applied using bidirectional zero-phase filtering. 
It is designed to match the response of the legacy FIR filter (Hamming window), with a shorter processing time.
This approach preserves the requested magnitude response while eliminating phase distortion.

**Bandpass filter parameters**

- Type : IIR bandpass
- Family : Chebyshev type II
- Frequency band : 0.16 Hz to 4 Hz by default ("Band-pass filter" in "Detection Criteria"); the upper edge of the passband is set to 98% of the high cutoff
- Stopbands : below 75% of the low cutoff and above 105% of the upper edge of the passband
- Passband ripple : 0.25 dB at most; stopband attenuation 46 dB at least
- Order : the lowest order that meets these specifications
- Form : second-order sections (SOS)
- Application : bidirectional zero-phase filtering (sosfiltfilt)

**Hours and Cycles**

"Maximum number of sleep cycles" (default 6) and "Maximum number of hours" (default 9) of the cohort report, on the page "Hours and Cycles" under "Output Files" in the steps column. The cycles and the hours after these numbers are not reported.

**Sleep Cycles**

| **Common settings**
| Define the sleep cycles criteria for your study, in "Sleep Cycles" under "Slow Wave" in the steps column.
| For more information, see :ref:`Sleep_Cycles_definition`.

**The modules**

The process of the tool reads the recordings with :ref:`module_psgreader`, delimits the sleep cycles with :ref:`module_sleepcyclesdelimiter` and selects the epochs of the chosen stages with :ref:`module_sleepstageevents`. The non valid events are reset by :ref:`module_resetsignalartefact`, the signals of the selected epochs are made by :ref:`module_signalsfromevents`, and the slow waves are detected by :ref:`module_slowwavedetector`. :ref:`module_discardevents` discards the slow waves longer than 4 s or in a non valid event, :ref:`module_slowwavesdetails` writes the reports and :ref:`module_psgwriter` writes the events in the annotation files.

References
----------

[1] Bouchard, M., Lina, J.-M., Gaudreault, P.-O., Lafrenière, A., Dubé, J., Gosselin, N., & Carrier, J. (2021). Sleeping at the switch. *eLife*, *10*, Article e64337. https://doi.org/10.7554/eLife.64337

Version history
---------------

* v2.1.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.6.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0 
    - Remove REM periods by default when detecting Slow Waves.
    - Slow Wave Density has been added to the Slow Wave report.
    - Refactored the output report to distinguish between elapsed clock time and sleep-stage time. 
    - Added new variables representing the combined N2 + N3 stages.
    - Events are discarded during non-specific channel artifacts.
    - Fixed reporting of events starting at sleep stage transitions.
    - Replaced the IIR delta passband filter with a FIR filter using a Hamming window to match the legacy tool.
    - Improve path, filename, and extension handling for sleep cycle warning log file.

* v2.8.0: Distributed with CEAMS package version 7.4.0 — Snooz 1.0.0
    - Added an error-handling workflow for PSG loading from workspaces, with failed files now displayed in the UI.
    - Added an error-handling workflow for duplicated sleep stages.
    - Replaced the FIR filter with an IIR filter to reduce processing time while maintaining performance equivalent to the legacy detector.
    - Fixed Results View to allow exploration of detected events marked on the signal.

* v2.11.1 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Slow-wave detection can now be performed on PSG recordings without sleep-stage scoring.
    - Added pos_peak_sec and neg_peak_sec as slow-wave characteristics and support for unscored data. 
    - Ensure the multilingual PSG header reader uses UTF-8 encoding to generate valid UTF-8 reports.
    - Added the per-event characteristics dictionary file for the slow-wave characteristics report.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.11.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool, including those shared with other tools (Sleep Cycles, Input Files, Non valid events), with new illustrations of a slow wave and of its phase. The references are in APA style, with a DOI link.
    - Corrected the name of step 3 (Detection Criteria).
    - Corrected the Detection Criteria and Output Files pages: the two frequencies are the cutoffs of the band-pass filter (not a criterion on the wave frequency), the characteristics are saved in the folder "slow_wave_characteristics", and the characteristics file has no positive peak amplitude.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - “Select all” and “Reset all files” in the “Non valid events” step are faster with many files. With no file selected, the search and “Select all” act on the events of all the files, and the search ignores the case.
    - The “Input Files” step checks the annotations of each file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error, instead of the question about missing annotation files and the table of sleep stage warnings. See :ref:`annotation_check`.
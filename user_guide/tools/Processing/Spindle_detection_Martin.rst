.. _Spindle_detection_Martin:

===============================
Detect Spindles with Martin
===============================

A spindle is "a train of distinct waves with frequency 11-16 Hz (most commonly 12-14 Hz) with a duration ≥0.5 s, usually maximal in amplitude using central derivations" [1]

This tool allows for the detection of spindles in specific sleep stages using the algorithms from Martin et al. (2013) [2].

The single parameter of the algorithm, "the percentile threshold," is editable, with the default value set to 95.

The spindle events detected are added into the annotation file (.tsv, .STS or .ent).

The event information is :

   * **group** : the group of the event.
   * **name** : the name of the event.
   * **start_sec** : the onset of the event in seconds (time elapsed from the lights off).
   * **duration_sec** : The duration of the event in seconds.
   * **channels** : The list of channels on which the events occurs.

Two additional output reports are available : 
   
   **1. Spindle characteristics by event level**
      Files with the signal characteristic of each spindle event. One file per recording, one row per event.

      The characteristics included are : 

         * Duration (s)
         * Dominent frequency (Hz), where spectral energy is maximum
         * Average frequency (Hz) counting peaks
         * Peak-to-peak amplitude (µV)
         * Duration from onset to maximum peak-to-peak amplitude (s)
         * Root Mean Square (rms) amplitude (µV)
         * RMS-Duration products (µV*s)

      See :ref:`spindle_Martin_characteristics_info_csv` for the variable definition. 

   **2. Spindle characteristics averaged by subject level**
      A file with the spindle characteristics averaged per subject.  One file for the cohort, one row per channel.

      The characteristics included are : 

      * spindle count
      * the average spindle characteristics listed above
         - total (all selected stages)
         - per sleep stage
         - per sleep cycle
         - per clock hour
         - per hour spent in each sleep stage

      See :ref:`spindle_Martin_cohort_info_csv` for the variable definition. 

.. note::
   RSAI (RMS Spindle Activity Index) is the sum of RMS-Duration products across all spindles. Other spindle characteristics are averaged values.

Filtering Information
---------------------------

During feature extraction, the EEG signal is band-pass filtered in the sigma band (11.1-14.9 Hz; 30th order).
The filter is a Butterworth design implemented in second-order sections (SOS) and applied using bidirectional zero-phase filtering.
This approach preserves the desired magnitude response while eliminating phase distortion.

**Bandpass filter parameters:**

- Type: IIR bandpass
- Family: Butterworth
- Frequency band: 11.1-14.9 Hz
- Order: 30 (internally halved before the forward and backward passes)
- Form: second-order sections (SOS)
- Application: bidirectional zero-phase filtering (filtfilt)


Steps
-----------------

| **Common settings** 
| Define the sleep cycles criteria for your study. 
| For more information, see :ref:`Sleep_Cycles_definition`.

**1 - Input Files**

Start by opening your PSG files (.edf, .sts or .eeg). 

- **European Data Format (EDF)** : 
  
  The annotation file (a .tsv file in the Snooz format) is required with the .edf file. Both files must be saved in the same directory and share the exact same filename.

- **Stellate format (up to version 6.2)** : 
  
  The corresponding .sig file is required with the .sts. Both files must be saved in the same directory and share the exact same filename.

- **NATUS format (version 9.1)** : 
  
  (*CEAMS users only*) The entire NATUS subject folder is required.

For more details on accepted formats, see :ref:`accepted_format`.

**2 - Non valid events**

Select events to disable the spindle detection.

.. warning::
   
   Artefacts must be previously detected and saved in the annotation file.

**3 - Detection Settings**

| The user must define the following parameters:
|  **Spindle Duration**: Define the minimum and maximum duration of retained spindles.  
|  **Sleep Stage**: Choose the sleep stage(s) in which to detect spindles.
|  **Sleep Cycle**: Optionally detect spindles only within sleep cycles.
|  **REM Period**: Optionally exclude REM periods from the analysis.

**4 - Output Files**

Select which reports to generate.

Report
-----------------

.. toctree::
   Spindle_detector_Martin/spindle_Martin_characteristics_info_csv
   Spindle_detector_Martin/spindle_Martin_cohort_info_csv
      
References
-----------------

   [1] Iber, C., American Academy of Sleep Medicine, 2007. The AASM Manual for the Scoring of Sleep and Associated Events: Rules, Terminology and Technical Specifications. American Academy of Sleep Medicine. 

   [2] N. Martin et al., "Topography of age-related changes in sleep spindles," Neurobiol. Aging, vol. 34, no. 2, pp. 468-476, Feb. 2013, doi: 10.1016/j.neurobiolaging.2012.05.020.


Version History
-----------------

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

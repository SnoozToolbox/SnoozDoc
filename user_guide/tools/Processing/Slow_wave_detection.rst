.. _Slow_wave_detection:

===============================
Detect Slow Waves
===============================

This tool detects slow waves, on specific sleep stages, with the algorithms inspired from (Bouchard et al. 2021) [1]

The detection criteria are editable, but below are the default ones, along with a schematic of a typical slow wave signal to help the user understand the slow wave characteristics included in the output report. 

.. image:: ./Slow_Wave_detector/slow_wave_default_criteria.png
   :width: 800
   :alt: Alternative text    
   :align: center

The slow wave events detected are added into the annotation file (.tsv, .STS or .ent).

The event information is :

   * **group** : the group of the event.
   * **name** : the name of the event.
   * **start_sec** : the onset of the event in seconds (time elapsed from the lights off).
   * **duration_sec** : The duration of the event in seconds.
   * **channels** : The list of channels on which the events occurs.

Three additional output reports are available : 
   
   **1. Slow wave characteristics by event level**
      Files with the signal characteristic of each slow wave event. One file per recording, one row per event.

      The characteristics included are : 
      
         * Total wave duration (s): corresponds to T on image (A)
         * Frequency (Hz): inverse of total duration (1/T on image A)
         * Peak-to-peak amplitude (µV): corresponds to H to D on image (A)
         * Negative peak amplitude (µV): corresponds to H on image (A)
         * Negative half-wave duration (s): duration of negative portion
         * Negative peak occurrence (s): time from wave onset to negative peak
         * Positive half-wave duration (s): duration of positive portion
         * Positive peak occurrence (s): time from wave onset to positive peak
         * Slopes (µV/s)
            - Slope to negative peak (µV/s): from zero-crossing to negative peak
            - Slope from positive peak (µV/s): from positive peak to zero-crossing
            - Transition slope (µV/s): from negative peak to positive peak
         * Transition frequency (Hz): inverse of twice the peak-to-peak interval [1/(2*tau) on image A]

      See :ref:`slow_wave_characteristics_info_csv` for the variable definition. 

   **2. Sleep stages**
      Files with the sleep stages selected for detection (useful to compute the slow wave density per division of the night). One file per recording, one row per sleep stage. Not written for recordings without sleep stages.

   **3. Slow wave characteristics averaged by subject level**
      A file with the slow wave characteristics averaged per subject.  One file for the cohort, one row per channel.

      The characteristics included are : 

      * slow wave count
      * the average slow wave characteristics listed above
         - total (all selected stages)
         - per sleep stage
         - per sleep cycle
         - per clock hour
         - per hour spent in each sleep stage

      See :ref:`slow_wave_cohort_info_csv` for the variable definition. 
   
.. note::
   
   The Three outputs are needed for the slow wave classifier.

Filter Information
--------------------

The filter used in the Slow Wave detector is a Chebyshev type II design implemented in second-order-section (SOS) form and applied using bidirectional zero-phase filtering. 
It is designed to match the response of the legacy FIR filter (Hamming window), with a shorter processing time.
This approach preserves the requested magnitude response while eliminating phase distortion.

**Bandpass filter parameters:**

- Type: IIR bandpass
- Family: Chebyshev type II
- Frequency band: 0.16 Hz to 4 Hz by default (Band-pass filter in step 3 - Detection Criteria); the upper edge of the passband is set to 98% of the high cutoff
- Stopbands: below 75% of the low cutoff and above 105% of the upper edge of the passband
- Passband ripple: 0.25 dB at most; stopband attenuation: 46 dB at least
- Order: the lowest order that meets these specifications
- Form: second-order sections (SOS)
- Application: bidirectional zero-phase filtering (sosfiltfilt)


Steps
-----------------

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

   Select events to disable the slow wave detection.

   .. warning::
      
      Artefacts must be previously detected and saved in the annotation file.

**3 - Detection Criteria**

   Choose the criteria to detect slow wave and select the sleep stages you want to detect slow wave in.

**4 - Output Files**

   Select which reports to generate.


Report
---------------------------------------------------

.. toctree::
   Slow_Wave_detector/slow_wave_characteristics_info_csv
   Slow_Wave_detector/slow_wave_cohort_info_csv


References
-----------------
[1] Bouchard, M., Lina, J.-M., Gaudreault, P.-O., Lafrenière, A., Dubé, J., Gosselin, N., Carrier, J., 2021. Sleeping at the switch. Elife 10, e64337. https://doi.org/10.7554/eLife.64337


Version History
-----------------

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
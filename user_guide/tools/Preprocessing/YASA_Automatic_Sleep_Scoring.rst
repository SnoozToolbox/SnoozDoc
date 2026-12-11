.. _YASA_Automatic_Sleep_Scoring:

===============================
Score Sleep Stages with YASA 
===============================

Description
-----------

The YASA tool automatically detects sleep stages from polysomnography (PSG) files. 
It processes the entire recording in 30-second epochs, assigning a sleep stage to each epoch. 
The tool can perform detection using a single EEG electrode, with central electrodes (e.g., C3, C4) being preferred.

To enhance the algorithm's performance, you can optionally include one EOG (electrooculography) and one EMG (electromyography) channel, which can improve classification accuracy. 

For more details, refer to the official YASA documentation: https://raphaelvallat.com/yasa/.

Additionally, in Snooz, you can select up to four high-priority EEG channels as input. 
This allows the tool to determine the result with the highest confidence for each channel.

.. note:: Based on the internal analysis of Snooz, configurations combining central channels with one frontal and one occipital channel typically demonstrate marginally better performance.

Algorithm Details
-----------------

The YASA sleep staging algorithm is an open-source tool trained on over 30,000 hours of polysomnographic (PSG) sleep data across diverse populations.

**Data Processing:**
   - The algorithm uses a central EEG channel, along with optional EOG and EMG channels.
   - Signals are downsampled to 100 Hz and bandpass-filtered between 0.4 Hz and 30 Hz.

**Feature Extraction:**
   - Time and frequency domain features are extracted from the EEG signal, and optionally from the EOG and EMG signals.
   - Features are calculated for each 30-second epoch of raw data.

**Smoothing and Normalization:**
   - A smoothing approach is applied to incorporate contextual information across features.
   - Smoothed features are z-scored for each night.

**Machine Learning Classification:**
   - A LightGBM classifier, a tree-based gradient-boosting model, is used for sleep stage classification.

**Performance Evaluation:**
   - The algorithm's performance is evaluated using standardized metrics, including:
      - Accuracy
      - Cohen's kappa
      - Matthews correlation coefficient
      - Confusion matrices
      - F1-scores

Output Files
------------
In both modes, the detected sleep stages are stored in a Snooz .tsv annotation file (If the annotation file was provided, the detected sleep stages will be stored in the same annotation file).

When running in "Compare with Expert Scoring" mode, three more outputs are saved in the destination folder:
   - The expert annotated and predicted hypnogram along with the confusion matrix, accuracy, average confidence, and Kappa score are exported as a PDF file named as the PSG file.
   - The hypnodensity plot is exported as a separate PDF file (<PSG filename>_hypnodensity_plot.pdf).
   - A complete cohort report is generated in a tsv file (YASA_sleep_staging_metrics_cohort_report.tsv), which includes the subject names, accuracy, average confidence, Kappa score, and f1-scores for each subject. New subjects are added at the end of the file.

When running in "Automatic Scoring" mode, the hypnodensity plot is saved as a PDF file next to the PSG file (<PSG filename>_hypnodensity_plot.pdf).

Steps
-----

**1. Input Files**

   - Open your PSG files (e.g., .edf, .eeg, or .sts).
   
   The YASA sleep scoring tool supports various input file formats, including EDF, NATUS, and Stellate.
  
  **Compare with Expert Scoring Mode:**
   - If validating the automatic scoring, provide the following annotation files in the same folder as the PSG file:
      - For EDF format: the Snooz .tsv annotation file is required.
      - For Stellate format: A .sig file is required.
      - (*CEAMS users only*) For NATUS format: The entire subject folder is required.

   For more details on accepted formats, see :ref:`accepted_format`.
   
  **Automatic Scoring Mode:**
   - No annotation files are needed.

- Use the settings from PSGreader to select the montage and channels for sleep scoring.
- You can run the tool in batch mode to score multiple files simultaneously.
- The only mandatory channel is the EEG channel. For improved accuracy, you can optionally include one EOG and one EMG channel.
- You can select up to four high-priority EEG channels as input, enabling the tool to determine the result with the highest confidence for each channel.
- Ensure that aliases are assigned to distinguish the selected channels.

**2. Export Scoring**
   - Choose between Automatic Scoring or Compare with Expert Scoring mode.
   - Define a new group name for the predicted scoring in the annotation file.

  .. warning::
     Changing the group name "stage" to a different value may prevent Snooz from correctly identifying sleep stages in other tools.

- For Automatic Scoring, no annotation files are required.
- For Compare with Expert Scoring, provide the necessary annotation files and specify the destination to save the results.
- To validate sleep stage scoring, expert annotations must be added to the annotation file (for an EDF file, its Snooz .tsv file) before running this tool. 
- Sleep stage annotations for gold standard are defined with group="stage", and the name values correspond to: 0 (W), 1 (N1), 2 (N2), 3 (N3), 5 (R), and 9 (Unscored).


.. note::
      Snooz is capable of processing discontinuous NATUS and Stellate files, which is a valuable feature given the prevalence of discontinuous clinical recordings.
      This feature is not available outside of Snooz, as YASA requires continuous files to run.
      
Evaluation of YASA Sleep Scoring Algorithm
===========================================

The YASA sleep scoring algorithm underwent rigorous evaluation on multiple datasets before its integration into Snooz and it achieved the same performance as the original YASA paper.

**An Overview of the results**
   - The expert annotated hypnogram, confusion matrix, accuracy, average confidence, and Kappa score for a subject are shown in **Figure 1**.

.. _results:

.. image:: ./YASA_Automatic_Sleep_Scoring/Hypnogram.png
   :width: 400
   :alt: Expert annotated and predicted hypnogram
   :align: center
.. rst-class:: center-caption

.. _results_2:

.. image:: ./YASA_Automatic_Sleep_Scoring/ConfusionMatrix.png
   :width: 350
   :alt: Confusion matrix
   :align: center
.. rst-class:: center-caption

**Figure 1:** The exported results of the YASA sleep scoring tool
   
   -  Figure 2 shows the hypnodensity plot generated by the YASA sleep scoring tool, which provides a visual representation of the probability of each sleep stage over time.

.. image:: ./YASA_Automatic_Sleep_Scoring/Hypnodensity.png
   :width: 500
   :alt: Hypnodensity plot
   :align: center

.. rst-class:: center-caption

**Figure 2:** The hypnodensity plot generated by the YASA sleep scoring tool

References
----------
[1] Vallat, R., & Walker, M. P. (2021). An open-source, high-performance tool for automated sleep staging. *Elife*, 10, e70092.


Version History
-----------------

* v0.1.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.3.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Supports discontinuous files.
    - Generates Hypnodensity plots.
* v2.4.0 : Distributed with CEAMS package version 7.4.0 — Snooz 1.0.0
    - Add error handling workflow for PSG loading from workspaces and display failed files in the UI.
    - Add error handling workflow for duplicated sleep stages.
* v2.6.1 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Support for writing sleep stages into Stellate format has been added.
    - Support for writing sleep stages into NATUS format has been added.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).
* v2.6.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool, including the Input Files page shared with other tools. The reference is in APA style, with a DOI link.
    - Fixed the messages of the Export Scoring step, which named the step '3 - Export Results'.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - The “Input Files” step checks the annotation file of each EDF file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. The sleep stages are not checked, since the tool scores them. At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error, instead of the question about missing annotation files. See :ref:`annotation_check`.

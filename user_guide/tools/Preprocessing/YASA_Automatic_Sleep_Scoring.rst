.. _YASA_Automatic_Sleep_Scoring:

===============================
Score Sleep Stages with YASA 
===============================

What it does and what you get
-----------------------------

The YASA tool automatically detects sleep stages from polysomnography (PSG) files. 
It processes the entire recording in 30-second epochs, assigning a sleep stage to each epoch. 
The tool can perform detection using a single EEG electrode, with central electrodes (e.g., C3, C4) being preferred.

The tool gives

* the detected sleep stages, stored in the Snooz .tsv annotation file (or the annotation file of the PSG file), in the group chosen in "Export Scoring";
* a hypnodensity plot (PDF) of each recording;
* with "Compare with the expert scoring", for each recording a PDF with the expert and predicted hypnograms and the agreement, and a cohort report of the agreement.

Before you start
----------------

**PSG files**

The YASA sleep scoring tool supports various input file formats, including EDF, NATUS, and Stellate.

- **EDF**: the .edf file and its annotation file (a .tsv file in the Snooz format) have the same filename and are in the same directory.
- **Stellate**: the .sig and .sts files have the same filename and are in the same directory.
- **NATUS**: (*CEAMS users only*) the entire NATUS subject folder is required.

For more details on accepted formats, see :ref:`accepted_format`.

**Compare with Expert Scoring Mode:**
   - If validating the automatic scoring, provide the following annotation files in the same folder as the PSG file:
      - For EDF format: the Snooz .tsv annotation file is required.
      - For Stellate format: A .sig file is required.
      - (*CEAMS users only*) For NATUS format: The entire subject folder is required.
   - To validate sleep stage scoring, expert annotations must be added to the annotation file (for an EDF file, its Snooz .tsv file) before running this tool. 
   - Sleep stage annotations for gold standard are defined with group="stage", and the name values correspond to: 0 (W), 1 (N1), 2 (N2), 3 (N3), 5 (R), and 9 (Unscored).

**Automatic Scoring Mode:**
   - No annotation files are needed.

**Channels**

- The only mandatory channel is the EEG channel. For improved accuracy, you can optionally include one EOG and one EMG channel.
- You can select up to four high-priority EEG channels as input, enabling the tool to determine the result with the highest confidence for each channel.
- Discontinuous files need at least one EEG channel with one EOG or EMG channel.

.. note:: Based on the internal analysis of Snooz, configurations combining central channels with one frontal and one occipital channel typically demonstrate marginally better performance.

.. _YASA_Automatic_Sleep_Scoring_run:

Run it step by step
-------------------

The example is a cohort of two NSRR recordings, ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, with their Snooz .tsv annotation files, which hold the expert sleep stages (see :ref:`first_analysis`). The predicted sleep stages are compared with them.

**1. "Input Files"**

#. Click "Add files" or "Add folders" to add your PSG files. You can run the tool in batch mode to score multiple files simultaneously. Each file gets the mark of the check of its annotation file (see :ref:`annotation_check`).
#. Use the settings from PSGreader to select the montage and channels for sleep scoring. Select a file in "PSG files", check that its montage is ticked in "Montages", and tick the channels in "Channels". In the example, ``EEG`` (C4-A1), ``EOG(L)`` and ``EMG``. Do it for each file.
#. Ensure that aliases are assigned to distinguish the selected channels. Highlight the channel labels, then click the button ">" of its alias in "Alias" ("EEG", "EOG" or "EMG"). Only the checked channels are included in the analysis.

.. image:: ./YASA_Automatic_Sleep_Scoring/yasa_input_files.png
   :width: 600
   :alt: The step Input Files with learn-nsrr01.edf selected, the channels EEG, EOG(L) and EMG ticked and added to the aliases EEG, EOG and EMG
   :align: center

**2. "Export Scoring"**

#. "Automatic scoring" is always on. Define a new group name for the predicted scoring in the annotation file, in "Group". In the example, ``stage_YASA``, to keep the expert sleep stages of the group ``stage``.
#. To compare the predicted sleep stages with the expert scoring, check "Compare with the expert scoring", click "Choose" and specify the destination to save the results ("Folder").
#. Click "Run".

.. warning::
   Changing the group name "stage" to a different value may prevent Snooz from correctly identifying sleep stages in other tools. With "stage", the predicted sleep stages replace the sleep stages of the annotation file.

.. image:: ./YASA_Automatic_Sleep_Scoring/yasa_export.png
   :width: 600
   :alt: The step Export Scoring with the group stage_YASA and Compare with the expert scoring checked, with the folder of the results
   :align: center

Results
-------

**The annotation file**

In both modes, the detected sleep stages are stored in a Snooz .tsv annotation file (If the annotation file was provided, the detected sleep stages will be stored in the same annotation file). They are written in the group of "Export Scoring", one event of 30 s per epoch, named 0 (W), 1 (N1), 2 (N2), 3 (N3) or 5 (R).

In the example, ``learn-nsrr01.tsv`` gets 1364 sleep stages ``stage_YASA`` and ``learn-nsrr02.tsv`` 1195. The log of the run gives the agreement of each recording ("The overall agreement is 84.24%" and "90.79%").

**The other files**

When running in "Automatic Scoring" mode, the hypnodensity plot is saved as a PDF file next to the PSG file (<PSG filename>_hypnodensity_plot.pdf).

When running in "Compare with Expert Scoring" mode, three more outputs are saved in the destination folder:
   - The expert annotated and predicted hypnogram along with the confusion matrix, accuracy, average confidence, and Kappa score are exported as a PDF file named as the PSG file.
   - The hypnodensity plot is exported as a separate PDF file (<PSG filename>_hypnodensity_plot.pdf).
   - A complete cohort report is generated in a tsv file (YASA_sleep_staging_metrics_cohort_report.tsv), which includes the subject names, accuracy, average confidence, Kappa score, and f1-scores for each subject. New subjects are added at the end of the file.

In the example, the folder holds ``learn-nsrr01.pdf``, ``learn-nsrr01_hypnodensity_plot.pdf``, the same two files of ``learn-nsrr02`` and the cohort report below (values rounded here).

.. list-table::
   :widths: 20 12 10 14 12 10 10 10 10
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - Subject Name
     - Accuracy
     - kappa
     - Average Confidence
     - F1-WAKE
     - F1-N1
     - F1-N2
     - F1-N3
     - F1-REM
   * - learn-nsrr01
     - 84.24
     - 0.78
     - 80.48
     - 84.41
     - 54.85
     - 93.85
     - 21.05
     - 79.78
   * - learn-nsrr02
     - 90.79
     - 0.87
     - 87.00
     - 97.16
     - 35.29
     - 87.95
     - 90.63
     - 82.99

**An Overview of the results**
   - The expert annotated hypnogram, confusion matrix, accuracy, average confidence, and Kappa score for a subject are shown in **Figure 1** (``learn-nsrr01.pdf`` of the example).

.. _results:

.. image:: ./YASA_Automatic_Sleep_Scoring/yasa_result_figure.png
   :width: 600
   :alt: The PDF of learn-nsrr01, with the expert and estimated hypnograms, the confusion matrix, the accuracy 84.24%, the average confidence 80.48% and the kappa 0.78
   :align: center
.. rst-class:: center-caption

**Figure 1:** The exported results of the YASA sleep scoring tool
   
   -  Figure 2 shows the hypnodensity plot generated by the YASA sleep scoring tool, which provides a visual representation of the probability of each sleep stage over time.

.. image:: ./YASA_Automatic_Sleep_Scoring/yasa_hypnodensity_figure.png
   :width: 600
   :alt: The hypnodensity plot of learn-nsrr01, the probability of each sleep stage per 30-second epoch, for the channels EEG, EOG(L), EMG and for the maximum confidence
   :align: center

.. rst-class:: center-caption

**Figure 2:** The hypnodensity plot generated by the YASA sleep scoring tool

Troubleshooting
---------------

**A file has a red or amber mark in "Input Files"**

The check of its annotation file found a problem to fix (red) or a note (amber). Point at the file to read what was found and what to do (see :ref:`annotation_check`).

**"Output directory does not exist"**

The folder of "Compare with the expert scoring" does not exist. Click "Choose" and choose a folder.

**The other tools do not find the predicted sleep stages**

They find the sleep stages in the group ``stage``. Run the tool again with the group ``stage``, or rename the group with :ref:`Annotations_Editor`.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Export Scoring**

* **"Group"**: the group of the predicted sleep stages in the annotation file (default "stage").
* **"Compare with the expert scoring"**: compares the predicted sleep stages with the expert sleep stages of the annotation file, group ``stage`` (unchecked by default). Its "Folder" receives the PDF files and the cohort report.

**Algorithm Details**

The YASA sleep staging algorithm is an open-source tool trained on over 30,000 hours of polysomnographic (PSG) sleep data across diverse populations [1].

To enhance the algorithm's performance, you can optionally include one EOG (electrooculography) and one EMG (electromyography) channel, which can improve classification accuracy. 

Additionally, in Snooz, you can select up to four high-priority EEG channels as input. 
This allows the tool to determine the result with the highest confidence for each channel.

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

For more details, refer to the official YASA documentation: https://raphaelvallat.com/yasa/.

.. note::
      Snooz is capable of processing discontinuous NATUS and Stellate files, which is a valuable feature given the prevalence of discontinuous clinical recordings.
      This feature is not available outside of Snooz, as YASA requires continuous files to run.

**Evaluation of YASA Sleep Scoring Algorithm**

The YASA sleep scoring algorithm underwent rigorous evaluation on multiple datasets before its integration into Snooz and it achieved the same performance as the original YASA paper.

**The modules**

The process of the tool reads the recordings with :ref:`module_psgreader` and gives the channels their aliases with :ref:`module_aliassignals`. :ref:`module_sleepstageevents` and :ref:`module_signalsfromevents` take the signals of the scored epochs. :ref:`module_yasasleepstaging` scores the sleep stages, :ref:`module_psgwriter` writes them in the annotation file, and :ref:`module_sleepstagingexportresults` saves the plots and the cohort report.

References
----------

[1] Vallat, R., & Walker, M. P. (2021). An open-source, high-performance tool for automated sleep staging. *eLife*, *10*, Article e70092. https://doi.org/10.7554/eLife.70092

Version history
---------------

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

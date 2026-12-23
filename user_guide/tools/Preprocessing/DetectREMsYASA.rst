.. _DetectREMsYASA:

===============================
Detect REM events with YASA
===============================

What it does and what you get
-----------------------------

This tool utilizes the Yet Another Spindle Algorithm (YASA) [3] rapid eye movements (REMs) detector algorithm. It also classifies the REM sleep into phasic and tonic mini-epochs.

The tool gives

* the REMs detected events and the phasic and tonic mini-epochs, added in the annotation files (.tsv, .sts or .ent) depending of the format used;
* the REMs report of the cohort, one line per recording, generated with the sleep stages ("Scored" in "Detector Step");
* two folders of **REMs characteristics** (rems_characteristics) and **REMs sleep stages** (rems_sleep_stages), saved in the folder of the cohort report.

Before you start
----------------

**PSG files**

PSG files including header and events are needed.

- **European Data Format (EDF)** :

  The annotation file (a .tsv file in the Snooz format) is required with the .edf file. Both files must be saved in the same directory and share the exact same filename.

- **Stellate format (up to version 6.2)** :

  The corresponding .sig file is required with the .sts. Both files must be saved in the same directory and share the exact same filename.

- **NATUS format (version 9.1)** :

  (*CEAMS users only*) The entire NATUS subject folder is required.

For more details on accepted formats, see :ref:`accepted_format`.

.. note:: Annotation files are not required for the functionality of this tool. However, if provided, they must include sleep staging. The REMs report is only generated with the sleep stages (Scored, in Detector Step). Without them (Unscored), the tool performs REMs detection solely based on the algorithm's detection criteria, on the whole recording. The marks of the files in this step follow the choice, and the sleep stages are checked only for a scored detection (see :ref:`annotation_check`).

.. note:: If you do not have annotation files, we highly recommend using the "Score Sleep Stages with YASA" tool first to generate an annotation file, and then running this tool for more reliable REMs detection.

**Channels**

This tool requires the selection of 2 EOG channels per recording for REMs detection.

.. _DetectREMsYASA_run:

Run it step by step
-------------------

The example is a cohort of two NSRR recordings, ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, with their Snooz .tsv annotation files (see :ref:`first_analysis`).

**The introduction, "Detect REMs YASA"**

The introduction lists the steps, the sleep stages needed and the accepted files. Two pages are under it in the steps column.

* "Algorithm's Details" describes the detector (see `Settings and algorithm details`_).
* "Sleep Cycles" defines the sleep cycles of the REMs report. The default criteria, "Aeschbach 1993", work for a first run (see :ref:`Sleep_Cycles_definition`).

Click "Next".

.. image:: ./DetectREMsYASA/rem_intro.png
   :width: 600
   :alt: The introduction of the tool, with its 4 steps, the sleep stages and the accepted files
   :align: center

.. image:: ./DetectREMsYASA/rem_sleep_cycles.png
   :width: 600
   :alt: The page Sleep Cycles with the criteria Aeschbach 1993
   :align: center

**1. "Input Files"**

#. Click "Add files" or "Add folders" to add the PSG files. Each file gets the mark of the check of its annotation file, and "Annotation check" under the list sums it up (see :ref:`annotation_check`).
#. Select a file in "PSG files" to see its montages and its channels. Check that its montage is ticked in "Montages".
#. In "Channels", tick the 2 EOG channels of the file, here ``EOG(L)`` and ``EOG(R)``. Do it for each file.

.. image:: ./DetectREMsYASA/rem_input_files.png
   :width: 600
   :alt: The step Input Files with the two NSRR recordings and the channels EOG(L) and EOG(R) ticked
   :align: center

**2. "Detector Step"**

The defaults work for a first run. The REM events are added with the group "REM" and the name "YASA_REM". Keep "Scored" when the annotation files hold the sleep stages.

"Hours and Cycles", under this step in the steps column, sets the maximum number of sleep cycles (6) and hours (9) of the REMs report.

.. image:: ./DetectREMsYASA/rem_detector.png
   :width: 600
   :alt: The Detector Step with its default values, Scored and Remove the outliers ticked
   :align: center

.. image:: ./DetectREMsYASA/rem_hours_cycles.png
   :width: 600
   :alt: The page Hours and Cycles with 6 sleep cycles and 9 hours
   :align: center

**3. "Mini-Epoch Classification Step"**

The defaults work for a first run. The mini-epochs are added with the group "REM" and the names "EOG_Phasic" and "EOG_Tonic", and last 3 s.

.. image:: ./DetectREMsYASA/rem_mini_epochs.png
   :width: 600
   :alt: The Mini-Epoch Classification Step with the group REM, the names EOG_Phasic and EOG_Tonic and mini-epochs of 3 s
   :align: center

**4. "Output File"**

#. In "REM report for the cohort", click "Browse" and choose the .tsv file of the REMs report.
#. Click "Run".

.. image:: ./DetectREMsYASA/rem_output_file.png
   :width: 600
   :alt: The step Output File with the file of the REMs report for the cohort
   :align: center

Results
-------

**The annotation files**

The REMs detected events and the phasic and tonic mini-epochs are added in the annotation files (.tsv, .sts or .ent) depending of the format used.
If the annotation file already includes events with the same group and name as the events to be added, the existing entries will be removed before adding the new ones.

Each event is defined by :
   1. group : The group where the events are added (i.e. REM).
   2. name : The name of the event (i.e. YASA_REM)
   3. start_sec : The onset of the event in second.
   4. duration_sec : The duration of the event in second.
   5. channels : The list of channels on which the event occurs.

In a Snooz .tsv annotation file, the name ends with ``@@`` and the channel of the event, for EDFbrowser (see :ref:`EDFbrowser_compatibility`). In the example, ``learn-nsrr01.tsv`` gets 42 REM events and 2380 mini-epochs (34 phasic), and ``learn-nsrr02.tsv`` gets 132 REM events and 1200 mini-epochs (112 phasic).

.. code-block:: text

   group  name                start_sec  duration_sec  channels
   REM    EOG_Phasic@@EOG(L)  10065.0    3.0           ['EOG(L)']
   REM    YASA_REM@@EOG(L)    10067.44   0.72          ['EOG(L)']
   REM    EOG_Phasic@@EOG(L)  10068.0    3.0           ['EOG(L)']

**The REMs report**

The file chosen in "Output File" has one line per recording, with the REMs of the R epochs in total, per sleep cycle, per clock hour and per hour in the stage. The file ``<name>_info.tsv``, written next to it, describes each column. The REMs report is only generated with the sleep stages ("Scored" in "Detector Step").

In the example, the first columns of the totals are as below. The phasic percentage is the ratio of the total REM event duration to the total duration of the R epochs.

.. list-table::
   :widths: 25 25 25 25 25
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - filename
     - total_R_valid_min
     - total_R_rems_count
     - total_R_amplitude_uV
     - total_R_phasic_pct
   * - learn-nsrr01
     - 119.0
     - 42
     - 158.78
     - 0.50
   * - learn-nsrr02
     - 60.0
     - 132
     - 184.43
     - 3.25

**The REMs characteristics and sleep stages**

The tool also provides two folders of **REMs characteristics** (rems_characteristics) and **REMs sleep stages** (rems_sleep_stages), saved in the folder of the cohort report, including some parameters for each specific REM event for more detailed analysis.

The **characteristics folder** includes two files per recording, and ``YASA_REM_info.tsv``, which describes the columns of the event files.
   - **Event file** (``learn-nsrr01_YASA_REM.tsv``) : Contains all events in Snooz annotation format, with the cycle, the stage and the amplitude of each REM.
   - **Summary file** (``learn-nsrr01_YASA_REMs_summary.tsv``) : contains the following characteristics of the REMs:
      - LOC and ROC absolute amplitude at REM peak (in uV)
      - LOC and ROC absolute rise and fall slopes (in uV/s)
      - Start, end, duration, and peak of each REM event (in seconds)

The **sleep stages folder** includes one file per recording (``learn-nsrr01_YASA_REM_stages.tsv``), with the R epochs in which the REMs are detected.

**Report information**

.. toctree::
   DetectREMsYASA/REMs_Per-event_Report_info
   DetectREMsYASA/REMs_Per-subject_Report_info

Troubleshooting
---------------

**A file has a red or amber mark in "Input Files"**

The check of its annotation file found a problem to fix (red) or a note (amber). Point at the file to read what was found and what to do. With "Scored", the annotation file must hold the sleep stages (see :ref:`annotation_check`).

**No REMs report is written**

The REMs report is only generated with the sleep stages ("Scored" in "Detector Step").

**"Remove the outliers" removed no REM**

The outliers are removed only when at least 50 REMs are detected. In the example, ``learn-nsrr01`` has 42 REMs, so no outlier is removed.

**The recordings have no annotation file**

Use :ref:`YASA_Automatic_Sleep_Scoring` first to generate an annotation file with the sleep stages, then run this tool.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Detector Step**

In this step the user can set the parameters for the detection of REMs using YASA. The following parameters can be adjusted:
   - **Group** ("REM events"): The group category in the annotation file (default is "REM").
   - **Name** ("REM events"): The name of the event in the annotation file (default is "YASA_REM").
   - **Amplitude**: Minimum and maximum amplitude of the peak of the REM (default is 50 to 325 µV).
   - **Duration**: Minimum and maximum duration of the REM (default is 0.3 to 1.5 s).
   - **REM frequency**: Minimum and maximum frequency of the REM (default is 0.5 to 5 Hz). The LOC and ROC signals are filtered in this band before the detection.
   - **Relative prominence**: Scales the minimum prominence threshold as a fraction of minimum amplitude. (e.g., 0.5 means peaks must stand out by at least half of the minimum amplitude). The default is 0.8.
   - **Remove the outliers**: If checked, the algorithm will remove outliers detected by the IsolationForest model. Note that this step will only be applied if at least 50 REMs are detected. It is checked by default.
   - **Sleep stages**: If "Scored" is selected, the algorithm will only consider the REM sleep (R) epochs for detection, and the REMs report is generated. If "Unscored" is selected, the algorithm detects the REMs on the whole recording, without the sleep stages, and no REMs report is generated. The default is "Scored".

**Hours and Cycles**

"Maximum number of sleep cycles" (default 6) and "Maximum number of hours" (default 9) of the REMs report. The cycles and the hours after these numbers are not reported.

**Mini-Epoch Classification Step**

In this step, the user can set the parameters for the classification of REMs into phasic and tonic mini-epochs.

General definition:
   - **Tonic REM**: Corresponds to more stable REM activity with minimal eye movements and lower physiological variability.
   - **Phasic REM**: is characterized by bursts of rapid eye movements, transient muscle activity, and increased neural and autonomic activation. This separation enables more detailed investigation of REM sleep dynamics and related biomarkers.

Mini-epochs classification parameters:
   - **Group** ("Mini-epoch events"): The group category in the annotation file (default is "REM").
   - **Phasic name** and **Tonic name**: The name of the event in the annotation file (default is "EOG_Phasic" and "EOG_Tonic").
   - **Window length**: The duration of the mini-epoch in seconds, 3, 5, 10 or 30 (default is 3 seconds).

The REM sleep epochs are divided into mini-epochs of the chosen length. A mini-epoch is phasic when it holds at least a third of the duration of a detected REM, tonic otherwise.

**Sleep Cycles**

The sleep cycles of the REMs report are defined in "Sleep Cycles" (see :ref:`Sleep_Cycles_definition`).

**The algorithm**

This algorithm uses the idea from the methodologies proposed in [1] and [2], primarily building upon Agarwal’s [2] approach, which applies amplitude thresholding to the negative product of the LOC and ROC filtered signals.
Using this technique, the algorithm identifies signal peaks and extracts key features, including the duration of the REM period, the peak absolute values of ROC and LOC, as well as the absolute rise and fall slopes for both signals.

If the user selects the "Remove outliers" option (Detector Step), the outliers are detected with an Isolation Forest (scikit-learn) and removed from the detected REMs. This step is only applied when at least 50 REMs are detected.

.. note:: With the sleep stages (Scored, in Detector Step), a REM event is retained when the epoch at one third of its duration from its start, or at one third of its duration from its end, is scored REM sleep (R). Other events are discarded. (This rule is important when a REM event is detected at the transition of two sleep stages.)

**- Usage points:**
   - All output parameters of this algorithm are computed using the filtered LOC and ROC signals. The filtering process is based on the REM frequency band defined in the Detector Step.
   - For optimal results, the user should apply this detection only to artifact-free REM sleep data.


The example of the REMs events in two EOG channels left and right are shown in **Figure 1**.

.. image:: ./DetectREMsYASA/Eyes_movement.png
   :width: 700
   :alt: Example of REMs events
   :align: center
.. rst-class:: center-caption


**Figure 1:** The example of REMs events in two EOG channels left and right

**The modules**

The process of the tool reads the recordings with :ref:`module_psgreader`, delimits the sleep cycles with :ref:`module_sleepcyclesdelimiter` and selects the R epochs with :ref:`module_sleepstageevents`. The REMs are detected by :ref:`module_remsdetectionyasa`, the mini-epochs are made by :ref:`module_eventsubdivision` and classified by :ref:`module_remseventstominiepochs`. :ref:`module_remsdetails` writes the REMs report and the characteristics, and :ref:`module_psgwriter` writes the events in the annotation files.

References
----------

[1] Yetton, B. D., Niknazar, M., Duggan, K. A., McDevitt, E. A., Whitehurst, L. N., Sattari, N., & Mednick, S. C. (2016). Automatic detection of rapid eye movements (REMs): A machine learning approach. *Journal of Neuroscience Methods*, *259*, 72–82. https://doi.org/10.1016/j.jneumeth.2015.11.015

[2] Agarwal, R., Takeuchi, T., Laroche, S., & Gotman, J. (2005). Detection of rapid-eye movements in sleep studies. *IEEE Transactions on Biomedical Engineering*, *52*\ (8), 1390–1396. https://doi.org/10.1109/TBME.2005.851512

[3] Vallat, R., & Walker, M. P. (2021). An open-source, high-performance tool for automated sleep staging. *eLife*, *10*, Article e70092. https://doi.org/10.7554/eLife.70092

Version history
---------------

* v2.0.0 : Distributed with CEAMS package version 7.0.0 — Snooz beta 2.0.0
   - Initial release of the tool.

* v3.3.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
   - Added the REMs report to the tool output.
   - Updated the tool UI to be more user-friendly.
   - Fixed reporting of events starting at sleep stage transitions.
   - Improved path, filename, and extension handling for the sleep cycle warning log file.

* v3.4.0 : Distributed with CEAMS package version 7.4.0 — Snooz 1.0.0
   - Added an error-handling workflow for PSG loading from workspaces and displayed failed files in the UI.
   - Added an error-handling workflow for duplicated sleep stages.

* v3.6.2 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
   - Added the mini-epoch classification step to the tool.
   - Added the cohort-level (per-subject) REM activity report to the tool output.
   - Added the per-event characteristics dictionary file for the REM characteristics report.
   - Ensured that the multilingual PSG header reader uses UTF-8 encoding to generate valid UTF-8 reports.
   - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v3.6.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
   - Redesigned the pages and the step descriptions of the tool, including those shared with other tools (Sleep Cycles, Input Files), with a new illustration of the REM events. The references are in APA style, with a DOI link.
   - Corrected the descriptions of the outlier removal (Algorithm's Details) and of the location of the REM characteristics folder, saved next to the cohort report (Output File).
   - Removed the Parameters Description step: the detection criteria are described in the tooltips of Detector Step.
   - The “Input Files” step checks the annotations of each file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. The sleep stages are checked only for a scored detection (“Scored” in the step of the detector). At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error, instead of the two warnings about missing annotation files. See :ref:`annotation_check`.

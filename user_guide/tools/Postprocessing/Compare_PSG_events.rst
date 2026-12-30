.. _Compare_PSG_events:

===============================
Evaluate Detected Events
===============================

What it does and what you get
-----------------------------

A tool to compare two sets of events, such as detections versus expert annotations, to evaluate the performance of a detector.
This tool can also be used to evaluate the concordance between the scoring of two experts.

The tool gives, for each PSG file, in the folder of the PSG file (see `Results`_)

* a performance file (.tsv) with the evaluation metrics in the samples domain and in the events domain, one column per channel;
* optionally, the true positive (TP) events, and the false negative and false positive (FN/FP) events, in two more .tsv files.

Before you start
----------------

* The PSG files must be scored in sleep stages. The events are compared in the selected sleep stages only.
* Both sets of events must be saved in the annotation file of each PSG file (the .tsv file in the Snooz format for an .edf file), for example the events scored by an expert and the events written by a detector of Snooz.
* The events are compared channel by channel. An expert event and a detection match only when they are annotated on the same channel.

.. _Compare_PSG_events_run:

Run it step by step
-------------------

The example compares two scorings of the oxygen desaturations of the two NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, saved with their Snooz .tsv annotation files in ``E:/NSRR`` (see :ref:`first_analysis`). The expert events are the desaturations scored by the NSRR (``SpO2 desaturation``). The detections are the desaturations detected by :ref:`Oxygen_saturation_report` with its defaults (group ``SpO2``, name ``desat_SpO2``, see :ref:`Oxygen_saturation_report_run`), written in the same annotation files. Both are annotated on the channel ``SaO2``.

**1. "PSG Input Files"**

Start by opening your PSG files (.edf, .sts or .eeg). Click "Add files" or "Add folders". Each file gets the mark of the check of its annotation file, and "Annotation check" under the list sums it up (see :ref:`annotation_check`).

- **European Data Format (EDF)**

  The annotation file (a .tsv file in the Snooz format) is required with the .edf file. Both files must be saved in the same directory and share the exact same filename.

- **Stellate format (up to version 6.2)**

  The corresponding .sig file is required with the .sts. Both files must be saved in the same directory and share the exact same filename.

- **NATUS format (version 9.1)**

  (*CEAMS users only*) The entire NATUS subject folder is required.

For more details on accepted formats, see :ref:`accepted_format`. No channel is selected in this step, the events keep their own channels.

In the example, add ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``.

.. image:: ./Compare_PSG_events/cmp_input_files.png
   :width: 600
   :alt: The step PSG Input Files with the two NSRR recordings, their valid annotations and the event groups of learn-nsrr01
   :align: center

**2. "Expert annotation"**

Select for each PSG file the expert events as gold standard.

Select a file in "PSG files" to see its events in "Events", and check the event groups or names. "Select All" and the search act on the events of the selected files, or of all the files when no file is selected. "Reset all files" unchecks the events of all the files.

In the example, check the name ``SpO2 desaturation`` of the group ``SpO2 desaturation`` in each file.

.. image:: ./Compare_PSG_events/cmp_expert.png
   :width: 600
   :alt: The step Expert annotation with SpO2 desaturation checked for learn-nsrr01
   :align: center

**3. "Detector annotation"**

Select for each PSG file the detections to be compared against the expert events.

The events are checked as in "Expert annotation".

In the example, check the name ``desat_SpO2`` of the group ``SpO2`` in each file.

.. image:: ./Compare_PSG_events/cmp_detector.png
   :width: 600
   :alt: The step Detector annotation with desat_SpO2 of the group SpO2 checked for learn-nsrr01
   :align: center

**4. "Output File"**

#. In "Sleep stages", select the sleep stages to perform the comparison in (i.e. "N2" for sleep spindles). "N2" and "N3" are checked by default.
#. In "Jaccard index threshold" (default 0.2), define the Jaccard index threshold to compute the performance evaluation. Jaccard index : ``(intersection between e and d) / (union of e and d)``
#. In "Suffix" (default ``_perf.tsv``), define the suffix of the output file.
#. Optionally, check "Export the true positive (TP) events" and "Export the false negative (FN) and false positive (FP) events".
#. Click "Run".

The output performance file is written in the same directory as the PSG file.
The output file is named as the PSG file with an additional suffix "_perf" and the extension .tsv.
One evaluation file per PSG file is generated.
Optionally, the true positive (TP) events and the false negative and false positive (FN/FP) events are exported in files named as the PSG file with the suffixes _TP and _FNFP.

In the example, check "N1", "N2", "N3" and "R" (the desaturations of the whole sleep), keep the threshold 0.2 and the suffix, and check the two exports.

.. image:: ./Compare_PSG_events/cmp_output.png
   :width: 600
   :alt: The step Output File with the stages N1, N2, N3 and R checked, the Jaccard index threshold 0.2, the suffix _perf.tsv and the two exports checked
   :align: center

Results
-------

In the example, the run took a few seconds. It wrote, in ``E:/NSRR``, the performance files ``learn-nsrr01_perf.tsv`` and ``learn-nsrr02_perf.tsv``, the files ``learn-nsrr01_TP.tsv`` (61 events) and ``learn-nsrr02_TP.tsv`` (7 events), and the files ``learn-nsrr01_FNFP.tsv`` (294 events) and ``learn-nsrr02_FNFP.tsv`` (161 events).

**The performance file**

The performance file has one row per metric and one column per channel of the events compared. The first column is named ``Performance (samples based on fs=100 Hz)`` and the row ``channel`` gives the channel of each column. The rows ending in ``-samples`` are the metrics in the samples domain, and the rows ending in ``-events`` the metrics in the events domain (see `Settings and algorithm details`_).

* ``FN-samples``, ``FP-samples``, ``TP-samples``, ``TN-samples``: the numbers of samples, at 100 Hz.
* ``precision-samples``, ``recall-samples``, ``f1-samples``, ``kappa-samples``, ``specificity-samples``, ``npv-samples`` (negative predictive value), ``ppv-samples`` (positive predictive value, the same as the precision), ``accuracy-samples``.
* ``FN-events``, ``FP-events``, ``TP-events``: the numbers of events.
* ``precision-events``, ``recall-events``, ``f1-events``.

In the example, the two scorings of the desaturations agree little, because the NSRR scorers and :ref:`Oxygen_saturation_report` use different criteria.

.. list-table::
   :widths: 40 30 30
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - Performance (samples based on fs=100 Hz)
     - SaO2 (learn-nsrr01)
     - SaO2 (learn-nsrr02)
   * - TP-samples
     - 95990
     - 12140
   * - precision-samples
     - 0.18
     - 0.06
   * - recall-samples
     - 0.26
     - 0.12
   * - kappa-samples
     - 0.06
     - 0.02
   * - FN-events
     - 172
     - 58
   * - FP-events
     - 122
     - 103
   * - TP-events
     - 61
     - 7
   * - f1-events
     - 0.29
     - 0.08

**The true positive and the FN/FP files**

The files ``<PSG filename>_TP.tsv`` and ``<PSG filename>_FNFP.tsv`` are annotation files in the Snooz format (columns ``group``, ``name``, ``start_sec``, ``duration_sec`` and ``channels``), one row per event.
The expert events are in the group ``annot_expert`` and the detections in the group ``annot_det``.
The TP file lists the expert events matched by a detection. The FN/FP file lists the expert events missed (FN, ``annot_expert``) and the detections that match no expert event (FP, ``annot_det``).

Troubleshooting
---------------

**"Add files in step '1-PSG Input Files'"**

Add the PSG files in "PSG Input Files" before clicking "Run".

**"Missing annotations"**

A window lists the files without expert or detector events selected. Click "OK" to run anyway, or "Cancel" to review the selection.

**The metrics are 0 or nan for a channel**

The expert events and the detections are compared channel by channel. Check that both are annotated on the same channel, and that they occur in the selected sleep stages.

**The performance file has more columns than expected**

When the performance file already exists, the metrics of each channel are written in its column, and the columns of the other channels are kept. Delete the file, or change the "Suffix", to start a new file.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Definition of the evaluation metrics**

Let's first define the variables

   * The **event** from the expert : ``e``
   * The **detection** : ``d``
   * True Positive (**TP**) : Correct detection (``e`` and ``d`` are the same).
   * False Positive (**FP**) : Incorrect detection (``d`` does not match any ``e``).
   * False negatives (**FN**) : Event missed (``e`` not detected)

Evaluation metrics

   * **Precision** : ``TP/(TP+FP)`` : Fraction of detections that are correct
   * **Recall** : ``TP/(TP+FN)`` : Fraction of events found
   * **F1 score** = ``2 x (precision x recall)/(precision + recall)``
   * **kappa** = ``(2 * (tp*tn - fn*fp))/((tp + fp)*(fp + tn) + (tp + fn)*(fn + tn))``

      .. warning::

         kappa is considered a conservative agreement because the expected agreement is removed from the score.

**The samples domain**

Metrics are computed in the samples domain, therefore the list of events ``e`` and ``d`` are sampled at 100 Hz and the units of TP, TN, FP, FN are samples.

i.e. TP-samples=500 means 500 samples from the expert events are correctly detected.

The true negatives (TN) are the samples of the selected sleep stages that are neither an expert event nor a detection.

* Pro : the performance evaluation is conservative (strict)
* Con : many shorter ``d`` can match a longer ``e`` without significant penalty, therefore not suited for event density.

**The events domain**

Metrics are also computed in the events domain with the use of the Jaccard index.

**Jaccard index** : ``(intersection between e and d) / (union of e and d)``

To consider a ``d`` as a TP, the Jaccard index must exceed a certain threshold.
Only one ``d`` can match a ``e``, the one with the highest Jaccard index.

* Pro : Suited for event density.
* Con : Need to define a Jaccard index threshold.

**The modules**

The process of the tool reads the recordings with :ref:`module_psgreader`, keeps the selected events in the selected sleep stages with :ref:`module_dictionary` and :ref:`module_filterevents`, renames them ``annot_expert`` and ``annot_det`` with :ref:`module_eventcombine`, computes the performance and writes the performance file with :ref:`module_eventcompare`, and writes the TP and FN/FP files with :ref:`module_tsvwriter`. The names of the output files are made with :ref:`module_constant` and :ref:`module_stringmanip`.

References
----------

The tool has no reference.

Version history
---------------

* v2.1.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.2.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Improved UI for consistent tool and input file descriptions.

* v2.3.0 : Distributed with CEAMS package version 7.4.0 — Snooz 1.0.0
    - Added error handling workflow for PSG loading from workspaces and display failed files in the UI.
    - Added error handling workflow for duplicated sleep stages.

* v2.5.1 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Fixed the TSV Writer module to support an empty list of annotations.
    - Improved validation dialogs using TableDialog.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.5.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool, including those shared with other tools (PSG Input Files, Expert annotation, Detector annotation).
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - “Select all” and “Reset all files” in the “Expert annotation” and “Detector annotation” steps are faster with many files. With no file selected, the search and “Select all” act on the events of all the files, and the search ignores the case.
    - The “Input Files” step checks the annotations of each file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error. See :ref:`annotation_check`.

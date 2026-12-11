.. _Compare_PSG_events:

===============================
Evaluate Detected Events
===============================

A tool to compare two sets of events, such as detections versus expert annotations, to evaluate the performance of a detector. 
This tool can also be used to evaluate the concordance between the scoring of two experts.

**Definition of the evaluation metrics**

Let's first define the variables :

   * The **event** from the expert : ``e``  
   * The **detection** : ``d``
   * True Positive (**TP**) : Correct detection (``e`` and ``d`` are the same).
   * False Positive (**FP**) : Incorrect detection (``d`` does not match any ``e``).
   * False negatives (**FN**) : Event missed (``e`` not detected)

Evalutation metrics :

   * **Precision** : ``TP/(TP+FP)`` : Fraction of detections that are correct
   * **Recall** : ``TP/(TP+FN)`` : Fraction of events found
   * **F1 score** = ``2 x (precision x recall)/(precision + recall)``
   * **kappa** = ``(2 * (tp*tn - fn*fp))/((tp + fp)*(fp + tn) + (tp + fn)*(fn + tn))``

      .. warning::

         kappa is considered a conservative agreement because the expected agreement is removed from the score.

Metrics are computed in the samples domain, therefore the list of events ``e`` and ``d`` are sampled at 100 Hz and the units of TP, TN, FP, FN are samples. 

i.e. TP-samples=500 means 500 samples from the expert events are correctly detected. 

* Pro : the performance evaluation is conservative (strict)
* Con : many shorter ``d`` can match a longer ``e`` without significant penalty, therefore not suited for event density.

Metrics are also computed in the events domain with the use of the Jaccard index. 

**Jaccard index** : ``(intersection between e and d) / (union of e and d)``

To consider a ``d`` as a TP, the Jaccard index must exceed a certain threshold.
Only one ``d`` can match a ``e``, the one with the highest Jaccard index.

* Pro : Suited for event density.
* Con : Need to define a Jaccard index threshold.

Steps
-----------------

**1 - PSG Input Files**

Start by opening your PSG files (.edf, .sts or .eeg). 

- **European Data Format (EDF)** : 
  
  The annotation file (a .tsv file in the Snooz format) is required with the .edf file. Both files must be saved in the same directory and share the exact same filename.

- **Stellate format (up to version 6.2)** : 
  
  The corresponding .sig file is required with the .sts. Both files must be saved in the same directory and share the exact same filename.

- **NATUS format (version 9.1)** : 
  
  (*CEAMS users only*) The entire NATUS subject folder is required.

For more details on accepted formats, see :ref:`accepted_format`.

**2 - Expert annotation**
	
Select for each PSG file the expert events as gold standard.

**3 - Detector annotation**
	
Select for each PSG file the detections to be compared against the expert events. 

**4 - Output File**

Select the sleep stages to perform the comparison in. (I.e. N2 for sleep spindles.)

Define the Jaccard index threshold to compute the performance evaluation. 

Jaccard index : ``(intersection between e and d) / (union of e and d)``

The output performance file is written in the same directory as the PSG file.
The output file is named as the PSG file with an additional suffix "_perf" and the extension .tsv.
One evaluation file per PSG file is generated.
Optionally, the true positive (TP) events and the false negative and false positive (FN/FP) events are exported in files named as the PSG file with the suffixes _TP and _FNFP.


Version History
-----------------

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

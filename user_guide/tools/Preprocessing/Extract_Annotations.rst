.. _Extract_Annotations:

==========================
Extract Snooz Annotations 
==========================

What it does and what you get
-----------------------------

To extract (selected) annotations from EDF(.tsv), Stellate(.sts) or (for CEAMS users) Natus(.ent) and write them in a Snooz .tsv file.

.. warning::

    If you extract annotations from a .tsv file, make sure to add a suffix to the output file to avoid overwriting the original .tsv file that includes all the annotations.

The tool gives

* for each PSG file, an output .tsv file in the Snooz format, in the folder of the PSG file, with the annotations and the sleep stages checked in the steps.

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

.. _Extract_Annotations_run:

Run it step by step
-------------------

The example extracts the respiratory events and the sleep stages of the two NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, saved with their Snooz .tsv annotation files in ``E:/NSRR`` (see :ref:`first_analysis`).

**1. "Input Files"**

Start by opening your PSG files (.edf, .sts or .eeg). Click "Add files" or "Add folders". Each file gets the mark of the check of its annotation file, and "Annotation check" under the list sums it up (see :ref:`annotation_check`). "Events details" lists the annotations of each file.

**2. "Select Annotations"**

Select the annotations to save in the ouput .tsv file for each PSG recordings. Check a group to check all its names, or check the names one by one. In the example, check ``Hypopnea`` and ``Obstructive Apnea`` for both files.

.. note::

    You can select multiple files from the PSG Files list to display the annotations for more than one file at a time. With no file selected, the annotations of all the files are shown.

.. image:: ./Extract_Annotations/ea_annotations.png
   :width: 600
   :alt: The step Select Annotations with the groups Hypopnea and Obstructive Apnea checked for the two recordings
   :align: center

**3. "Select Stages"**

Check the sleep stages to save in the output file, for each PSG file. The list shows the stage labels renamed for Snooz (stage group). The page works like "Select Annotations". In the example, check the stages ``0``, ``1``, ``2``, ``3`` and ``5`` of both files ("Select All" with no file selected).

**4. "Output Files"**

The extracted annotations are written in the same directory as the input file.  
The output file is named as the input file with the suffix defined by the user. Write the suffix in "Suffix", here ``_resp``, and leave "Add the time elapsed (HH:MM:SS) since the start of the recording" unchecked. Click "Run".

.. warning::

    "Suffix" shows ``.tsv`` when the tool opens, which means no suffix. Write a suffix before "Run", otherwise the annotation file of each EDF recording is replaced by the extracted annotations.

.. image:: ./Extract_Annotations/ea_output.png
   :width: 600
   :alt: The step Output Files with the suffix _resp and the time elapsed unchecked
   :align: center

Results
-------

**The output files**

The output file of each PSG file is written in its folder, named after it with the suffix and the extension .tsv. It has the columns of the Snooz annotation file.

* group is the category of the annotation, for example artifact. Annotations with different names can be in the same group.
* name is the text label of the annotation, for example art_snooz.
* start_sec is the onset of the annotation in seconds, for example 300.
* duration_sec is the duration of the annotation in seconds, for example 30.
* channels is the list of channels of the annotation, for example ['LOC', 'ROC'].
* time elapsed (HH:MM:SS) is optional. It is the time elapsed since the start of the PSG recording.

The name ends with ``@@`` and the channel of the annotation, for EDFbrowser (see :ref:`EDFbrowser_compatibility`).

In the example, ``E:/NSRR/learn-nsrr01_resp.tsv`` has 1364 sleep stages, 361 ``Hypopnea`` and 37 ``Obstructive Apnea``, and ``learn-nsrr02_resp.tsv`` has 1195 sleep stages, 101 ``Hypopnea`` and 5 ``Obstructive Apnea``. The annotation files ``learn-nsrr01.tsv`` and ``learn-nsrr02.tsv`` are not changed.

.. code-block:: text

   group     name                start_sec  duration_sec  channels
   stage     0                   0.0        30.0          ['']
   Hypopnea  Hypopnea@@THOR RES  1572.7     21.5          ['THOR RES']

Troubleshooting
---------------

**The annotation file of a recording has lost annotations**

The output file was written without a suffix and replaced the annotation file (see the warning of "Output Files"). Get the annotation file back from a copy, and write a suffix.

**A file has a warning or an error mark in "Input Files"**

Its annotation file has a problem. Click "Annotation validation report" for the details (see :ref:`annotation_check`).

**The output file has no sleep stages**

Check the stages in "Select Stages". The stage labels checked in "Select Annotations" keep their original labels, which may not be read as sleep stages (see "The sleep stages" in "Settings and algorithm details").

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Select Annotations and Select Stages**

* The annotations and the stages are checked file by file. With no file selected, "Select All" and the search act on all the files.
* "Reset all files" unchecks the annotations (or the stages) of all the files.
* "Reset the signal of excluded events" and "Analyze events only on their annotated channel" are greyed in this tool.

**The sleep stages**

To use the output file in Snooz, extract the sleep stages in "Select Stages". There, the valid stage labels are renamed for Snooz and are in the stage group. The original stage labels in the annotations are not read as sleep stages.

**Output Files**

* **"Suffix"**: added to the PSG file name to make the name of the output file. ``.tsv`` is added when it is missing.
* **"Add the time elapsed (HH:MM:SS) since the start of the recording"**: adds the column of the time elapsed (unchecked by default).

.. warning::

    The time elapsed is only for debug purpose and is not included in the Snooz annotation file format.
    Snooz does not support the time elapsed as part of its annotation file.  
    If you want to use the generated file as annotation file in Snooz, make sure to uncheck the option to add the "Time Elapsed".

**The modules**

The process of the tool reads the recordings with :ref:`module_psgreader`. :ref:`module_dictionary` gives the annotations and the stages checked for each file to :ref:`module_filterevents`, :ref:`module_eventcombine` puts them together, :ref:`module_stringmanip` makes the name of the output file, and :ref:`module_tsvwriter` writes it.

References
----------

The tool has no reference.

Version history
---------------

* v2.1.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.2.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Supports the new optional time elapsed column.

* v2.3.0 : Distributed with CEAMS package version 7.4.0 — Snooz 1.0.0
    - Add error handling workflow for PSG loading from workspaces and display failed files in the UI.
    - Add error handling workflow for duplicated sleep stages.

* v2.4.1 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Includes a fix in the TSV Writer module to support an empty list of annotations.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.4.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - “Select all” and “Reset all files” in the “Select Annotations” and “Select Stages” steps are faster with many files. With no file selected, the search and “Select all” act on the events of all the files, and the search ignores the case.
    - The “Input Files” step checks the annotation file of each EDF file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. The sleep stages are not checked, since the tool does not need them. At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error. See :ref:`annotation_check`.

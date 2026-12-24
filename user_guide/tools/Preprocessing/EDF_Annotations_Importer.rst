.. _EDF_Annotations_Importer: 

=============================
Import Annotations from EDF+ 
=============================

What it does and what you get
-----------------------------

This tool allows you to import annotations from an EDF+ file (from the signal EDF Annotations) and write them into the Snooz .tsv annotation file.

The tool gives

* the annotations of each EDF+ file, added to the Snooz .tsv annotation file of its PSG signal file. Sleep stages get the group ``stage``, the other annotations the group ``EDF annotations``, with their text as name.

Before you start
----------------

**Files**

* **Annotations**: EDF+ files with an "EDF Annotations" signal.
* **PSG**: the signal file (EDF or EDF+) of each EDF+ file. The annotations are added to its Snooz .tsv annotation file. For more details on accepted formats, see :ref:`accepted_format`.

The PSG signals file is mandatory to determine the start time of the recording, which can differ from the start time of the annotation file. Snooz adjusts the start time of the annotations to match the start time of the PSG signals file. 

Snooz supports a single PSG file with its corresponding Snooz .tsv annotation file. To import the annotations of several EDF+ files into the same PSG file, run the tool once per EDF+ file. The imported annotations are added to the Snooz .tsv annotation file. The annotations already in the file with the same group and name are replaced, and the imported sleep stages replace the existing sleep stages.

.. warning::

    Running this tool again replaces the annotations with the same group and name in the Snooz .tsv annotation file.

.. _EDF_Annotations_Importer_run:

Run it step by step
-------------------

The example is a cohort of two NSRR recordings, ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, with their Snooz .tsv annotation files (see :ref:`first_analysis`). Their sleep stages and arousals are also in two EDF+ files, ``learn-nsrr01_annot.edf`` and ``learn-nsrr02_annot.edf``, with the texts "Sleep stage W", "Sleep stage 1"... and "Arousal".

**1. "Input Files Step"**

Add your EDF+ files to import annotations and their corresponding PSG signal file (EDF or EDF+).

#. In "Annotation files", click "Choose files" and choose the EDF+ files.
#. In "PSG files", click "Choose files" and choose the PSG file of each EDF+ file, in the same order. Add both, even when the annotations are in the PSG file itself.
#. Click "Run".

.. note::

    The order of the EDF+ annotation files and their corresponding PSG signals file must be the same.

.. image:: ./EDF_Annotations_Importer/edfa_input_files.png
   :width: 600
   :alt: The Input Files Step with the EDF+ files learn-nsrr01_annot.edf and learn-nsrr02_annot.edf and their PSG files in the same order
   :align: center

Results
-------

**The annotation files**

The annotations are added to the Snooz .tsv annotation file of each PSG file.

* The sleep stages ("Sleep stage W", "Sleep stage 1", "Sleep stage 2", "Sleep stage 3", "Sleep stage 4", "Sleep stage R", "Sleep stage ?", and also "Sleep stage N1", "Sleep stage N2", "Sleep stage N3") get the group ``stage`` and the name of the Snooz stage (0, 1, 2, 3, 5 or 9). Sleep stage 4 is converted to N3 (value 3 in Snooz). They replace the existing sleep stages.
* The other annotations get the group ``EDF annotations``, with their text as name. They have no channel unless the text of the EDF+ annotation gives one.

In the example, the stages of the EDF+ files replace the same stages (1364 and 1195 epochs), and ``learn-nsrr01.tsv`` gets 194 annotations ``EDF annotations`` (``Arousal``) and ``learn-nsrr02.tsv`` 51. The log of the run says ``learn-nsrr01_annot.edf has been read.`` for each file.

.. code-block:: text

   group            name     start_sec  duration_sec  channels
   EDF annotations  Arousal  1687.1     12.6          ['']
   EDF annotations  Arousal  1796.2     6.6           ['']

Troubleshooting
---------------

**"The EDF Annotations signal is not found" or "The EDF Annotations signal is empty"**

Check that this file is the EDF+ file with the annotations of the recording, chosen in "Annotation files", and not its PSG file. Annotations saved in a text file are imported with :ref:`Import_Annotations_from_Text`.

**"Error reading the header of the edf file"**

Check that the file opens in an EDF viewer, such as EDFbrowser. If it does not, export it again from the software that scored or recorded it.

**"Error in the duration of the sleep stage"**

The sleep stages have several durations, none of 20 or 30 s. Export the sleep stages again from the scoring software in epochs of 20 or 30 s, or import them with :ref:`Sleep_Stages_Importer`.

**"EDFAnnotationsReader file not found"**

Check that the file was not moved, renamed or deleted after it was chosen, and that its drive is connected.

**The annotations are not at the right time**

Check that each EDF+ file is in the row of its PSG file. When the EDF+ file starts at another time than the PSG file, Snooz moves the annotations, and in this version the move is 10 times the difference of the start times (see "Settings and algorithm details"). Check the times of a few annotations in the Snooz .tsv annotation file.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

The tool has no setting other than the files. The annotations are read as below.

* **Start time.** The PSG signal file gives the start time of the recording. When the EDF+ file starts at another time, Snooz moves the annotations to align them with the PSG signal file. In this version, the move is the difference of the two start times multiplied by 10 (``delta_sec = delta.total_seconds()*10`` in the module). With an EDF+ file that starts 10 s after its PSG file, the annotations are moved 90 s later instead of 10 s.
* **Sleep stages.** An annotation whose text contains "Sleep stage" is a sleep stage. When the sleep stages have several durations, the stages longer than an epoch (20 or 30 s) are cut in epochs.
* **Text of an annotation.** When the text is an XML element with the attributes ``name`` and ``channel``, the name and the channel of the annotation are taken from it.
* **Duplicates.** The same annotation written twice is kept once.

**The modules**

The process of the tool reads the EDF+ files and their PSG files with :ref:`module_edfannotationsreader`, and :ref:`module_psgwriter` writes the annotations in the annotation file of each PSG file.

References
----------

The tool has no reference.

Version history
---------------

* v2.0.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1 (and later)
    - Initial release of the tool.

* v2.1.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Supports the new optional time elapsed column.

* v2.1.1 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.1.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool, including the settings view of the EDF Annotations Reader module.
    - Corrected the introduction: the annotations removed before the import are those with the same group and name, on every channel.
    - Fixed the Input Files Step: cancelling the file dialog emptied the list, and Clear all left empty rows.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.

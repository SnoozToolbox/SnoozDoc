.. _Annotations_Editor: 

========================
Edit Snooz Annotations
========================

What it does and what you get
-----------------------------

This tool allows you to delete or edit annotations in batches. Useful for making annotations across a cohort more concise. 

.. warning::

    At runtime the annotations in the original files will be overwritten if you ask any change via this tool.
    Make a copy of your annotation files (.tsv, .STS or .ent).

The tool gives

* the annotation file of each PSG file, with the annotations removed and renamed in the step "Remove or edit".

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

.. _Annotations_Editor_run:

Run it step by step
-------------------

The example works on copies of the two NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf`` with their Snooz .tsv annotation files, in ``E:/NSRR`` (see :ref:`first_analysis`). It removes the annotations ``SpO2 artifact`` and renames the group and the name ``Arousal ()`` to ``arousal``, in both recordings.

**1. "Input Files"**

Start by opening your PSG files (.edf, .sts or .eeg). Click "Add files" or "Add folders". Each file gets the mark of the check of its annotation file, and "Annotation check" under the list sums it up (see :ref:`annotation_check`).

**2. "Remove or edit"**

The annotations included in your cohort are displayed so you can remove or edit them. Uncheck the annotations to remove. To rename one, edit its label in the "Group-Name" column.

* In "Events from selection", the changes apply to the recording selected in "PSG Files".
* In "Events from cohort", the changes apply to all the recordings.

In the example, in "Events from cohort", uncheck ``SpO2 artifact``, then rename the group ``Arousal ()`` and its name ``Arousal ()`` to ``arousal``. "Original label" keeps the label saved in the files.

Press 'Export' to display all the changes that will be applied at runtime. Click "Run".

.. image:: ./Annotations_Editor/edit_editor.png
   :width: 600
   :alt: The step Remove or edit with SpO2 artifact unchecked and the group Arousal () renamed arousal in Events from cohort
   :align: center

Results
-------

**The annotation files**

The annotation file of each PSG file is written again, without the annotations removed and with the new labels. For an EDF file, the Snooz .tsv annotation file gets the column ``time elapsed (HH:MM:SS)``, and the names end with ``@@`` and the channel of the annotation, for EDFbrowser (see :ref:`EDFbrowser_compatibility`).

In the example, ``learn-nsrr01.tsv`` has no ``SpO2 artifact`` left (59 removed) and 194 annotations ``arousal`` (165 on ``EEG`` and 29 on ``EEG(sec)``). ``learn-nsrr02.tsv`` has 34 ``SpO2 artifact`` removed and 51 ``arousal``. The other annotations are not changed.

.. code-block:: text

   group    name          start_sec  duration_sec  channels  time elapsed (HH:MM:SS)
   arousal  arousal@@EEG  1687.1     12.6          ['EEG']   0:28:7.099999999999909

Troubleshooting
---------------

**A change was made on one recording only**

It was made in "Events from selection", which changes the selected recording. Make the change in "Events from cohort" for all the recordings.

**Two groups with the same label are shown twice in "Events from cohort"**

Click "Refresh". It merges the edited groups that have the same label and sorts the annotations by their new label.

**A change is not wanted**

Before "Run", click "Back to original labels". It undoes the changes made since the files were opened. After "Run", the annotation files are changed. Get them back from your copy.

**A file has a warning or an error mark in "Input Files"**

Its annotation file has a problem. Click "Annotation validation report" for the details (see :ref:`annotation_check`).

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Removing and renaming**

To remove annotations, uncheck their group or name. To rename them, edit the label in the "Group-Name" column. A name renamed to the group and name of other annotations joins them.

**Buttons**

* "Refresh" updates "Events from cohort". It merges the edited groups that have the same label and sorts the annotations by their new label.
* "Back to original labels" undoes the changes made since the files were opened.
* "Export" shows all the changes to apply at runtime, in tables you can download as TSV. The annotations to rename come first ("Edits to apply"), then the annotations to remove ("Annotations to remove").

**The modules**

The process of the tool reads the recordings with :ref:`module_psgreader`. :ref:`module_dictionary` gives the changes of each recording to :ref:`module_droprenameevents`, and :ref:`module_psgwriter` writes the annotation file.

References
----------

The tool has no reference.

Version history
---------------

* v2.1.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.2.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - UI improvements for consistent tool and input file descriptions.

* v2.3.0 : Distributed with CEAMS package version 7.4.0 — Snooz 1.0.0
    - Add error handling workflow for PSG loading from workspaces and display failed files in the UI.
    - Add error handling workflow for duplicated sleep stages.

* v2.4.1 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Fix to preserve original group and name labels in the views and avoid duplicates when multiple labels are renamed to the same value.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.4.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - The “Input Files” step checks the annotation file of each EDF file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. The sleep stages are not checked, since the tool does not need them. At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error. See :ref:`annotation_check`.
.. _Rename_files: 

===================
Rename Files
===================

What it does and what you get
-----------------------------

Rename a list of files based on user-defined renaming rules.  A common use case is renaming annotation files to ensure they match the corresponding PSG recording.

.. note::

    In many tools included in Snooz, users add the PSG files, and Snooz automatically searches for an annotation file within the same folder that shares the same filename.

The tool gives

* for each file of the list, a file with the new name, in the same folder, as a copy of the original file or in its place.

Before you start
----------------

Any kind of file can be renamed, for example Snooz .tsv annotation files or text files (.txt).

.. warning::

    Check that no file in the folder already has one of the new names, and that two files of the list do not get the same new name (for example with too few characters to keep). Such a file can be replaced.

.. _Rename_files_run:

Run it step by step
-------------------

The example gives the names of their PSG files to two annotation files, ``learn-nsrr01_annotations.tsv`` and ``learn-nsrr02_annotations.tsv``, saved in ``E:/NSRR`` with the NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf`` (see :ref:`first_analysis`).

**1. "Input Files"**

#. Choose the files to rename with "Choose files". Choosing files again replaces the list, and "Clear all" empties it. In the example, choose ``learn-nsrr01_annotations.tsv`` and ``learn-nsrr02_annotations.tsv``.
#. Define the renaming rules (see `Settings and algorithm details`_). In the example, write ``tsv`` in "File extension" and ``_annotations`` in "Pattern to remove", keep "All" checked in "Characters to keep" and leave "Prefix" and "Suffix" empty.
#. Choose whether to keep the original files with "Keep the original file" (checked by default, as in the example).
#. Click "Run".

.. image:: ./Rename_files/rf_input_files.png
   :width: 600
   :alt: The step Input Files with the two annotation files, the extension tsv and the pattern _annotations to remove, Keep the original file checked
   :align: center

Results
-------

The new files are written in the same folder as the original files. Each file copied or renamed is listed in the log, with the message "<file> copied to <new file>." or "<file> renamed to <new file>.".

In the example, ``E:/NSRR/learn-nsrr01_annotations.tsv`` is copied to ``E:/NSRR/learn-nsrr01.tsv`` and ``learn-nsrr02_annotations.tsv`` to ``learn-nsrr02.tsv``, the content unchanged. The original files stay, since "Keep the original file" is checked. The tools of Snooz now find the annotation file of each recording.

Troubleshooting
---------------

**A message says that the file could not be renamed (or copied)**

A file with the new name may already exist in the folder, or the new name is the name of the file itself (no rule changes it). Check the rules and the files of the folder.

**A message says that the file does not exist**

The file was moved, renamed or deleted after it was added to the list. Choose the files again.

**A file was not renamed**

Only the files with the extension written in "File extension" are renamed. Leave it empty to rename all the files.

**A file of the folder was replaced**

Its name was the new name of a file of the list (see the warning of "Before you start"). Get it back from a copy.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**The renaming rules**

Snooz applies them to the name of each file, without its extension, in this order, then puts the extension back

    - **"Pattern to remove"** every occurrence of the pattern is removed from the name (e.g., remove "_annotations" to rename "subject01_annotations.txt" as "subject01.txt").
    - **"Characters to keep"** only the first characters of the name are kept. Check "All" to keep the whole name (checked by default).
    - **"Prefix"** added at the start of the name (e.g., "visit1-" to rename "subject01.tsv" to "visit1-subject01.tsv").
    - **"Suffix"** added at the end of the name (e.g., "-visit1" to rename "subject01.tsv" to "subject01-visit1.tsv").

For example, ``subject01_annotations_v2.tsv`` with the pattern ``_annotations``, 9 characters to keep and the prefix ``visit1_`` becomes ``visit1_subject01.tsv``.

**"File extension"** selects the files of the list to rename. Only the files with this extension are renamed. Leave it empty to rename all the files (empty by default).

**"Keep the original file"** when checked, each file is copied under its new name and the original file stays. When unchecked, each file is renamed. It is checked by default.

**The modules**

The process of the tool is the module :ref:`module_renamefilelist`, which renames or copies the files.

References
----------

The tool has no reference.

Version history
---------------

* v2.0.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.1.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Fixed workspace loading to properly display files to rename.

* v2.1.1 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.1.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step description of the tool.
    - Corrected the description of "Keep the original file": when unchecked, the file is renamed, not overwritten.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.

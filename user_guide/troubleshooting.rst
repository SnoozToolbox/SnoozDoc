.. _troubleshooting:

=================
Troubleshooting
=================

The common problems, and what to do. When a run stops, start with the window at the end of the run and the log of the run (:ref:`run_log`): they tell which file stopped, in which module, and why.

.. contents:: Problems
   :local:
   :depth: 1


A file was not processed, or the run stopped
=============================================

The window at the end of the run lists each file that could not be processed, with the module that stopped it, why, and what to do. The other files are processed.

* Read **Why** and **What to do** in the window, or **Show the log** for the whole log.
* **Help** -> **Logs** shows the log of the last run, and **Help** -> **Log Folder** the folder of the log files.
* In a large cohort, **Show** -> **Stopped files** in the log window keeps the files that stopped, and its search box finds a file by its name. The summary at the end of the log lists every file with its result and its time, and **Save the file list...** saves this list for a spreadsheet.
* The problems below are the most frequent ones.


No sleep stages, or no annotation file
=======================================

Messages such as *"No event named '5' was found for learn-nsrr02.edf. The annotation file of this recording is missing, or it does not have these events."*, or a red mark next to the recording in Step ``1 - Input Files``.

* In Step ``1 - Input Files``, point at the recording to read what was found and what to do, or click **Annotation validation report** for all the files. See :ref:`annotation_check`.
* The annotation file must have the **same name** as the PSG file and be in the **same folder**. For an EDF file, it is a Snooz .tsv annotation file (``learn-nsrr01.edf`` and ``learn-nsrr01.tsv``). Its format is described in :ref:`annotation_file_format`.
* The sleep stages are the events of the group ``stage``, named ``0``, ``1``, ``2``, ``3``, ``5`` or ``9``. Check the file with **Validate Snooz Annotation File** (Preprocessing). See :ref:`sleep_staging_format`.
* Sleep stages saved in another format are imported first. See the table of :ref:`first_analysis`, section 2.
* Without any sleep stages, **Score Sleep Stages with YASA** scores them automatically.


Snooz could not open a file
============================

The message *"Snooz could not open learn-nsrr01.edf"* when you add files to a tool.

* Check that the file is an accepted PSG file: EDF, Stellate (.sig and .sts) or NATUS (CÉAMS users). See :ref:`accepted_format`.
* For an EDF file, its annotation file (.tsv) must have the same name, in the same folder, and be in the Snooz format (see :ref:`annotation_file_format`). **Validate Snooz Annotation File** checks it.
* An EDF+ file with its annotations inside: import them first with **Import Annotations from EDF+**.


A file is open in another program, or cannot be written
========================================================

Messages such as *"Snooz can not write in the file ... ensure the file is not already open"* or *Permission denied*.

* Close the file if it is open in another program (Excel, a PSG viewer), then run the tool again.
* Check that the folder can be written (a network drive that is connected, a folder that is not read-only).


A file was not found
=====================

Messages such as *"file not found"* or *"does not exist"*.

* Check that the file was not moved, renamed or deleted after it was added to the tool, and that its drive is connected.
* A workspace keeps the paths of its files. After moving the files, **Edit Paths In Snooz Workspace** (Preprocessing) changes the paths of the workspace.


A text file is not in UTF-8
============================

Messages about the *encoding*, *UTF-8* or a *codec* that cannot decode a file.

* Open the text file (.tsv, .csv, .txt) in a text editor and save it again with the UTF-8 encoding. In Excel, save it as *Unicode Text* or *CSV UTF-8*.


A channel is missing or empty
==============================

Messages about a *channel* or a *montage*.

* A channel chosen in the tool is missing or empty in this recording. Check the montage and the channels of the file in the **Input Files** step of the tool.
* The recordings of a cohort may name their channels differently: the **Alias** list of the Input Files step gives them a common name.


An error that the module did not expect
========================================

The message *"An error that the module did not expect (KeyError: ...)"*.

* Check the annotation file of the recording with **Validate Snooz Annotation File**: an annotation file that is not in the Snooz format often causes these errors. The format is described in :ref:`annotation_file_format`.
* If it is valid, use **Report this problem** in the log window (**Help** -> **Logs**). It copies the log and opens the feedback form: paste the log into the form.


The computer ran out of memory
===============================

* Close the other programs, or run the tool on fewer files at a time.


Snooz asks to restart
======================

A run stopped with a hint to restart Snooz.

* Restart Snooz and run the tool again. If it happens again, use **Report this problem** in the log window.


The tool asks to fix a step before running
===========================================

After **Run**, Snooz opens the step whose settings must be fixed, shows it in red and tells what to fix. Fix the setting, then click **Run** again.


The sleep stages have other names
==================================

Sleep stages named W, N1, N2, N3, R, or S1 to S4, are renamed as in Snooz with **Edit Annotations** (Preprocessing): 0, 1, 2, 3, 5. S4 is not supported: rename it 3 (N3). See :ref:`sleep_staging_format`.


A workspace does not open
==========================

A workspace keeps the version of the Snooz API it was saved with. A workspace saved with an older version of Snooz may not open: add the recordings and the channels to the tool again. See :ref:`import_file_selection`.

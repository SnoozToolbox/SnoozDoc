.. _Sleep_Stages_Importer:

===============================
Import Sleep Stage Text Vector
===============================

What it does and what you get
-----------------------------

Tool to import sleep stages from a text file (.csv, .tsv, .txt) into the Snooz .tsv annotation file.

The tool gives

* the sleep stages of each text file, written in the Snooz .tsv annotation file of its PSG file (named after the PSG file). Snooz creates the annotation file when it is absent.

Before you start
----------------

**PSG files**

PSG files are mandatory, and the only supported format is .edf. The Snooz .tsv annotation file of a PSG file is optional. For more details on accepted formats, see :ref:`accepted_format`.

**Sleep stage files**

One sleep stage text file (.csv, .tsv or .txt) per PSG file. The file can include extraneous columns.

.. warning::

    **File format**

    The sleep stages file must cover the entire recording, filling gaps with 'Unscored' stages. One sleep stage per row. When the file is shorter than the recording, the last epochs keep their stage in the annotation file ("Unscored" when it had none). A file longer than the recording is not imported.

A sleep stage file has no times. Snooz places its stages in order, from the start of the recording. The first stage goes to the first epoch (0 to 30 s), the second stage to the second epoch (30 to 60 s), and so on. If a stage is missing, all the stages after it are shifted.

The first row read (after "Rows to skip") is the row of the column titles. Start the file with a title row, such as ``Stage``.

.. _Sleep_Stages_Importer_run:

Run it step by step
-------------------

The example is a cohort of two NSRR recordings, ``learn-nsrr01.edf`` and ``learn-nsrr02.edf`` (see :ref:`first_analysis`), here without their Snooz .tsv annotation files. Their sleep stages are in two text files, ``hyp_learn-nsrr01.txt`` and ``hyp_learn-nsrr02.txt``, saved next to them, with the title row ``Stage`` and then one label per row (``W``, ``N1``, ``N2``, ``N3``, ``R``).

**1. "Input PSG Files"**

Click "Add files" or "Add folders" to add your PSG files (.edf). Each file gets the mark of the check of its annotation file, and "Annotation check" under the list sums it up (see :ref:`annotation_check`). In the example, the two files have an amber mark, with the note "No annotation file next to the EDF file, so no event and no sleep stage." The tool creates their annotation files.

**2. "Input Stages Files"**

Add one sleep stages text file per PSG file from step 1 and define the text file format.

#. In "Sleep stage files", click "Choose files" and choose the sleep stage files.
#. In "Sleep stage file names", write the "Prefix" and the "Suffix" that make the name of the sleep stage file from the name of the PSG file. In the example, the "Prefix" is ``hyp_`` and the "Suffix" is empty.
#. In "Sleep stage file format", check "Rows to skip", "Item separator", "Encoding", "Column of the stages" and "Stage duration". The defaults work for the example.
#. In "Stage renaming", define the original sleep stage labels from the text file to import to ensure proper renaming for the Snooz format. The defaults (``W``, ``N1``, ``N2``, ``N3``, ``R``, ``Mov``, ``Tech``, ``Unscored``) work for the example.
#. Click "Run".

.. image:: ./Sleep_Stages_Importer/issv_input_stages.png
   :width: 600
   :alt: The step Input Stages Files with the two sleep stage files hyp_learn-nsrr01.txt and hyp_learn-nsrr02.txt and the prefix hyp_
   :align: center

Results
-------

**The annotation files**

The sleep stages are written in the Snooz .tsv annotation file of each PSG file, in the group ``stage``, one event of 30 s per epoch. The name of the event is the Snooz label of the stage (0 Wake, 1 N1, 2 N2, 3 N3, 5 REM, 6 Movement, 7 Technician intervention, 9 Unscored). The sleep stages already in the annotation file are replaced.

In the example, the tool creates ``learn-nsrr01.tsv`` with 1364 sleep stages and ``learn-nsrr02.tsv`` with 1195 sleep stages. The log of the run says ``hyp_learn-nsrr01.txt is imported.`` for each file.

.. code-block:: text

   group  name  start_sec  duration_sec  channels  time elapsed (HH:MM:SS)
   stage  0     0          30            ['']      0:0:0
   stage  0     30         30            ['']      0:0:30
   stage  0     60         30            ['']      0:1:0

Troubleshooting
---------------

**"The sleep stages files is not found for the PSG filename"**

No sleep stage file has the name made from the PSG file name, the "Prefix" and the "Suffix". Check the "Prefix", the "Suffix" and "Filenames are case sensitive", and that the file is in "Sleep stage files". The extension of the sleep stage file is not part of its name.

**"The sleep stages renaming failed for the PSG filename", with "Missing values"**

A label of the sleep stage file is not in "Stage renaming". Write it in the row of its stage. ``Missing values : ['nan']`` can mean that the file has no title row and "Item separator" is None: add a title row, or choose the separator.

**"The sleep stages file includes more sleep stages than the length of the PSG filename"**

The sleep stage file has more stages than the recording has epochs, so it is not imported. Check "Rows to skip" and "Stage duration".

**"The sleep stages file could not be read"**

Check "Item separator" and "Encoding". Open the sleep stage file in Notepad++. It shows the separator (comma, tab or semicolon) and the encoding (menu "Encoding").

**The run stopped**

The user will be informed in the log if no sleep stages file is found for a PSG file or if any original label for sleep stages is missing from the renaming table. The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Sleep stage file names**

* **"Prefix"** and **"Suffix"**: inserted before and appended after the PSG file name to make the name of its sleep stage file, without the extension (empty by default). For example, with the prefix ``hyp_`` and the suffix ``_annotation``, the sleep stage file of ``subject1.edf`` is ``hyp_subject1_annotation``, with any extension (.txt, .csv...).
* **"Filenames are case sensitive"**: uncheck it if the sleep stage file name has a different case than the EDF file name (checked by default).

**Sleep stage file format**

* **"Rows to skip"**: the number of rows to skip before reading the sleep stages (default 0). Do not skip the row with the column titles.
* **"Item separator"**: the character used to separate the columns of the sleep stage file, ``\t`` (tab), ``;``, ``,`` or ``\r``. With None (the default), Snooz detects it.
* **"Encoding"**: the encoding of the sleep stage file, utf-8 (default), latin-1, utf-16, utf-32, iso-8859 or ascii.
* **"Column of the stages"**: the column of the stage labels, 1 for the first column (default 1).
* **"Stage duration"**: the duration of the stage of one row, 1, 2, 3, 5, 6, 10, 15 or 30 s (default 30 s). With a stage shorter than 30 s, one row every 30 s is kept.

**Stage renaming**

The label of each stage in the sleep stage files ("Label to import"), and the Snooz label it becomes. Every label used in the sleep stage files must be in the table. The defaults are ``W`` (Wake, 0), ``N1`` (1), ``N2`` (2), ``N3`` (3), ``R`` (REM, 5), ``Mov`` (Movement, 6), ``Tech`` (Technician intervention, 7) and ``Unscored`` (9). Let the default label of "Movement" and "Technician intervention" when not applicable.

**The modules**

The process of the tool reads the recordings with :ref:`module_psgreader`. :ref:`module_sleepstagesimporter` reads the sleep stage file of each recording and renames its stages, and :ref:`module_psgwriter` writes them in the annotation file.

References
----------

The tool has no reference.

Version history
---------------

* v2.1.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.3.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Update UI description for 'number of rows to skip' in text importers.
    - UI improvements for consistent tool and input file descriptions.
    - Improve path, filename, and extension handling.

* v2.3.1 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Fixed the "Original Label" text that was cut in the Input Stages Files step.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.3.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool, including the settings view of the Sleep Stages Importer module. The list of sleep stages files shows the file names (the whole path in a tooltip).
    - Corrected the introduction: when the file is shorter than the recording, the last epochs keep their stage in the annotation file.
    - Fixed the Input Stages Files step: cancelling the file dialog emptied the list, and Clear all left empty rows.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - The “Input Files” step checks the annotation file of each EDF file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. The sleep stages are not checked, since the tool imports them. At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error. See :ref:`annotation_check`.

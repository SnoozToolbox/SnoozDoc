.. _DominoScreen_Converter:

==============================================
Convert Annotations from DOMINOScreen
==============================================

What it does and what you get
-----------------------------

To convert the DOMINO ASCII annotation files (export ANALYSIS DATA - WITHOUT SLEEP PROFILE) to one Snooz .tsv annotation file per recording folder, named after the EDF file of the folder. The sleep profile gives the sleep stages (group stage).

.. warning::

    The .tsv file named after the EDF file, in each folder, is replaced by the converted file.

The tool gives

* in each recording folder, the Snooz .tsv annotation file of its EDF file, with the sleep stages and the annotations of the DOMINO files;
* the log file, with one row per DOMINO file, that says ``Success`` or gives the reason the file was not converted.

Before you start
----------------

**Folders**

One folder per recording, with its EDF file and all the ASCII files exported from DOMINO (ANALYSIS DATA - WITHOUT SLEEP PROFILE).

* **EDF file.** The PSG file of the recording. The Snooz annotation file gets its name. When a folder has several EDF files, Snooz uses the first one. A folder without an EDF file is skipped.
* **DOMINO files.** The sleep profile and the event files exported from DOMINO, as ASCII files (.txt). DOMINO files in another format are skipped and listed in the log file.

**Supported Formats**

* Sleep profile  

    .. code-block:: rst

        Signal ID: SchlafProfil\profil
        Start Time: 08/03/2016 0:14:00
        Unit: 
        Signal Type: Discret
        Events list: N4,N3,N2,N1,REM,Wake,Movement
        Rate: 30 s

        00:14:00,000; Wake
        00:14:30,000; Wake
        00:15:00,000; Wake
  
* Annotations from the expert  
  
    .. code-block:: rst

        Signal ID: FlowD\flow
        Start Time: 08/03/2016 0:14:00
        Unit: s
        Signal Type: Impuls

        00:22:48,246-00:23:00,246; 12;Hypopnea
        00:40:04,219-00:40:19,219; 15;Obstructive Apnea
        00:54:16,219-00:55:26,219; 70;Obstructive Apnea
        01:36:57,630-01:37:16,870; 19;Flow Limitation

**Examples of supported annotation files**

* Cardiac Events
* Classification Arousals
* Classification PTT
* Classification Systolic
* Effort DC Events
* Effort Int Events
* Flow Events
* Phase Angle Events
* PLM Events
* Sleep profile
* Snore Events
* Spindle  K
* SpO2 Events

.. _DominoScreen_Converter_run:

Run it step by step
-------------------

The example is a cohort of two NSRR recordings, ``learn-nsrr01.edf`` and ``learn-nsrr02.edf`` (see :ref:`first_analysis`), each in its own folder, ``E:/NSRR/learn-nsrr01`` and ``E:/NSRR/learn-nsrr02``. Each folder has three DOMINO files written from the NSRR annotations of the recording, for example in ``E:/NSRR/learn-nsrr01``

* ``Sleep profile - learn-nsrr01.txt``, the sleep stages (2 columns, ``Rate: 30 s``);
* ``Flow Events - learn-nsrr01.txt``, the hypopneas and obstructive apneas (3 columns, ``Signal ID: FlowD\flow``);
* ``SpO2 - learn-nsrr01.txt``, recorded values of the SpO2 (2 columns, no ``Rate``), a file the tool does not convert.

.. code-block:: text

   Signal ID: FlowD\flow
   Start Time: 01/01/1985 21:58:17
   Unit: s
   Signal Type: Impuls

   22:24:29,700-22:24:51,200; 22;Hypopnea
   22:24:59,400-22:25:11,900; 12;Hypopnea

**1. "Input Folders"**

Add the recording folders to convert, then choose the log file of the conversion.

#. In "Recording folders", click "Choose folders" and select the folders ``E:/NSRR/learn-nsrr01`` and ``E:/NSRR/learn-nsrr02``.
#. In "Log file", click "Browse" and choose the log file, here ``E:/NSRR/domino_log.tsv``.
#. Click "Run".

.. image:: ./DominoScreen_Converter/domino_input.png
   :width: 600
   :alt: The step Input Folders with the two recording folders of the example and the log file domino_log.tsv
   :align: center

Results
-------

**The annotation files**

A Snooz annotation file (.tsv) is written in each folder, named after its EDF file. It has the five columns of the Snooz annotation file (``group``, ``name``, ``start_sec``, ``duration_sec``, ``channels``), with the events of all the converted DOMINO files of the folder, sorted by ``start_sec`` (see "How the files are converted" in "Settings and algorithm details").

In the example, ``E:/NSRR/learn-nsrr01/learn-nsrr01.tsv`` has 1364 sleep stages (group ``stage``) and 398 events of the group ``flow`` (361 ``Hypopnea`` and 37 ``Obstructive Apnea``). ``learn-nsrr02.tsv`` has 1195 sleep stages and 106 events ``flow``. The ``Start Time`` of ``learn-nsrr01`` is 21:58:17, so its times are 17 s late (see "How the files are converted").

.. code-block:: text

   group  name      start_sec  duration_sec  channels
   stage  0         17.0       30.0          []
   stage  0         47.0       30.0          []
   flow   Hypopnea  1589.7     21.5          []

**The log file**

A .tsv file with one row per DOMINO file, and the columns ``recording`` (the EDF file name, or the folder when the row is about the whole folder), ``filename`` (the DOMINO file, or ``all``) and ``warning``. Its first column, without a title, is a row number. In the example

.. code-block:: text

   	recording	filename	warning
   0	learn-nsrr01	SpO2 - learn-nsrr01.txt	2 columns format but no Rate
   0	learn-nsrr01	Flow Events - learn-nsrr01.txt	Success
   0	learn-nsrr01	Sleep profile - learn-nsrr01.txt	Success

Troubleshooting
---------------

**A DOMINO file is missing in the annotation file**

Look at its row in the log file. ``Success`` means it was converted. Another warning gives the reason it was skipped (see "Unsupported format" in "Settings and algorithm details").

* ``Header was not found``. The header is not followed by a blank line.
* ``empty``. The file has no row after the header.
* ``2 columns format but no Rate`` (or ``no Signal ID``, ``no start_time ID``). The file is not a sleep profile or another file of events with a fixed duration, for example recorded values.
* ``3 columns format but no unit`` (or ``no Signal ID``, ``no start_time ID``). The header of an annotation file is not complete.
* ``Unexpected number of columns ({n_columns})``. The rows do not have 2 or 3 columns separated by semicolons.

**"does not include any edf file, folder is skipped"**

The folder has no EDF file. Add the EDF file of the recording to the folder. In this case, the tool writes in the skipped folder an empty .tsv file named after the EDF file of the folder before it in the list, and stops with an error when the skipped folder is the first one. Delete that file.

**"has more than one edf files"**

The folder has several EDF files. The annotation file is named after the first one, given in the message. Keep one recording per folder.

**The events are a few seconds late**

The ``Start Time`` of the DOMINO files does not end with 00 seconds (see "How the files are converted" in "Settings and algorithm details").

**"Add a folder to convert" or "Define a file to save the conversion log warning message"**

Snooz shows these messages at "Run" when "Recording folders" or "Log file" is empty. Choose the folders and the log file in "Input Folders".

**The run stopped**

The window at the end of the run gives the reason and what to do, for example a file that cannot be written because it is open in another program. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**How the files are converted**

A DOMINO file has a header, a blank line, then one row per event. The columns of a row are separated by semicolons (``;``). Snooz counts the columns of the first row to know the format of the file, then writes each row as an event with the five columns of the Snooz annotation file.

The times become seconds from the ``Start Time`` of the header. The date is not read. A time earlier than the ``Start Time`` is taken as the next day. For example, with the ``Start Time`` 23:57:00, the time 00:10:00 gives 780 s.

Only the hours and the minutes of the ``Start Time`` are subtracted, not its seconds. With the ``Start Time`` 21:58:17, the row 21:58:17 gives 17 s instead of 0 s, and every event of the file is 17 s later than in the recording. The ``Start Time`` of the examples on this page ends with 00 seconds, so their times are right.

**Sleep profile (2 columns, the time and the stage)**

* ``group`` is ``stage``, because the ``Signal ID`` ends with ``\profil``.
* ``name`` is the number of the stage in Snooz (0 Wake, 1 N1, 2 N2, 3 N3, 4 N4, 5 REM, 6 Movement).
* ``start_sec`` is the time of the row minus the ``Start Time``, in seconds.
* ``duration_sec`` is the ``Rate`` (in s or ms).
* ``channels`` is empty.

Another DOMINO file with 2 columns and a ``Rate`` is converted the same way. Its group is the end of the ``Signal ID`` and its names are kept.

The sleep profile example above gives these events.

.. list-table::
   :header-rows: 1

   * - group
     - name
     - start_sec
     - duration_sec
     - channels
   * - stage
     - 0
     - 0
     - 30
     - []
   * - stage
     - 0
     - 30
     - 30
     - []
   * - stage
     - 0
     - 60
     - 30
     - []

**Annotations from the expert (3 columns, the start and end times, the duration and the name)**

* ``group`` is the end of the ``Signal ID``, after the last backslash (``flow`` in the example).
* ``name`` is the 3rd column.
* ``start_sec`` is the start time of the row minus the ``Start Time``, in seconds.
* ``duration_sec`` is the end time minus the start time. The duration in the 2nd column is not read.
* ``channels`` is empty.

The annotations example above gives these events. In the last row, the duration is 19.24 s, from the times, while the 2nd column says 19.

.. list-table::
   :header-rows: 1

   * - group
     - name
     - start_sec
     - duration_sec
     - channels
   * - flow
     - Hypopnea
     - 528.246
     - 12
     - []
   * - flow
     - Obstructive Apnea
     - 1564.219
     - 15
     - []
   * - flow
     - Obstructive Apnea
     - 2416.219
     - 70
     - []
   * - flow
     - Flow Limitation
     - 4977.63
     - 19.24
     - []

**Unsupported format**

Snooz skips a DOMINO file in these cases, and the log file gives the reason.

* It has 2 columns, without a ``Signal ID``, a ``Start Time`` or a ``Rate``.
* It has 3 columns, without a ``Signal ID``, a ``Start Time`` or a ``Unit``.
* It has another number of columns, or no row.
* Its header is not followed by a blank line.

The recorded or computed values are skipped. Their files have a value at each time instead of events, and no ``Rate``, as in this example.

* Recorded or computed values 

    .. code-block:: rst

        Signal ID: SchlafFFT\AFV
        Start Time: 17/11/2010 23:57:00
        Unit: Hz
        Signal Type: Analog
        
        23:57:00,000; 11
        23:57:01,000; 11
        23:57:02,000; 12
        23:57:03,000; 14

**Examples of unsupported annotation files**

* Systolic PTT
* Act
* Alpha+Beta FFT
* Average Frequency Value
* BF
* Delta FFT
* Diastolic
* Diastolic PTT
* Generic
* Heart Rate
* HRV HF
* HRV LF
* Integral EMG
* Light
* MAP
* Markers
* Obstruction
* Phase Angle
* Position
* PTT Raw
* Sigma FFT
* Sleep Profile Reliability
* SpO2
* SVB
* Systolic

**The modules**

The process of the tool is the :ref:`module_dominoconverter` module. It reads the DOMINO files of each folder, writes the annotation file of each folder and the log file.

References
----------

The tool has no reference.

Version history
---------------

* v2.0.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.2.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - UI improvements for consistent tool and input file descriptions.

* v2.2.1 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.2.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool, including the settings view of the Domino Converter module.
    - Corrected the introduction: the sleep profile is converted to sleep stages, and the .tsv file of each folder is replaced.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
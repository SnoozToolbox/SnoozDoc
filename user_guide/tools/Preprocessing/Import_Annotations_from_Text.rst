.. _Import_Annotations_from_Text:

==============================
Import Annotations from Text 
==============================

What it does and what you get
-----------------------------

Tool to import annotations from a text file (.csv, .tsv, .txt) into the Snooz .tsv annotation file.

The tool gives

* the annotations of each text file, appended to the Snooz .tsv annotation file of its PSG file (named after the PSG file). Snooz creates the annotation file when it is absent.

Before you start
----------------

**PSG files**

PSG files are mandatory, and the only supported format is .edf. The Snooz .tsv annotation file of a PSG file is optional. For more details on accepted formats, see :ref:`accepted_format`.

**Text files**

One text file (.tsv, .txt or .csv) per PSG file, with the annotations to import, one per row. The annotation file to be imported must be saved in the same location as the PSG file.

.. warning::
    The annotation file must **not** have the same filename as the PSG file, otherwise Snooz will attempt to load it as a Snooz .tsv annotation file.
    To prevent processing errors, please specify a **prefix** and/or **suffix** for the annotation file.

.. _Import_Annotations_from_Text_run:

Run it step by step
-------------------

The example is a cohort of two NSRR recordings, ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, with their Snooz .tsv annotation files (see :ref:`first_analysis`). The arousals of each recording are in a text file saved next to it, ``learn-nsrr01_arousals.csv`` and ``learn-nsrr02_arousals.csv``, with a title row and 4 columns separated by commas.

.. code-block:: text

   name,start,duration,channel
   Arousal,1687.1,12.6,EEG
   Arousal,1796.2,6.6,EEG

**1. "Input PSG Files"**

Select the PSG files for which you want to import additional annotations. You can select multiple files at once. Click "Add files" or "Add folders". Each file gets the mark of the check of its annotation file, and "Annotation check" under the list sums it up (see :ref:`annotation_check`).

**2. "Link PSG and Text file"**

Specify how the PSG filename links to the annotation filename using a prefix and suffix. Define the file extension of the annotation file. TSV, TXT, and CSV formats are supported. In the example, "Prefix" is empty, "Suffix" is ``_arousals`` and "Extension" is ``csv``.

.. image:: ./Import_Annotations_from_Text/ita_link.png
   :width: 600
   :alt: The step Link PSG and Text file with the suffix _arousals and the extension csv
   :align: center

**3. "Text File Format"**

Specify the format of the annotation text file. The default values read a text file written like a Snooz .tsv annotation file. In the example

#. "Item separator" is ``,`` and "Rows to skip" is 0 (the row of the column titles is not counted).
#. "Time" is chosen with both time formats empty, since the onset and the duration are in seconds.
#. In "Column index", the text file has no group, so uncheck the box of "Group", check "Define a group" and write ``arousal_csv``. "Name" is 1, "Onset/Center" is 2, "Duration" is 3 and "Channels" is 4.
#. Click "Run".

.. image:: ./Import_Annotations_from_Text/ita_format.png
   :width: 600
   :alt: The step Text File Format with the separator comma, the times in seconds, the group arousal_csv defined and the columns 1 to 4
   :align: center

Results
-------

**The annotation files**

Annotations will be appended to the Snooz .tsv annotation file for each corresponding PSG file (named after the PSG file).
Any previously saved annotations in the file with the same group and name as the new annotations, on every channel, will be deleted before appending the new data.

The columns of the Snooz .tsv annotation file are as follows:
   1. group : The category of the annotation (annotations with different names can be grouped into the same category), e.g. spindle
   2. name: The text label of the annotation, e.g., spindle_a7
   3. start_sec: The onset of the annotation in seconds, e.g., 300
   4. duration_sec : The duration of the annotation in second, e.g., 0.9
   5. channels : The list of channels on which the annotation occurs, e.g., [C3-A2]

The name ends with ``@@`` and the channel of the annotation, for EDFbrowser (see :ref:`EDFbrowser_compatibility`), and the file also gets the column ``time elapsed (HH:MM:SS)``. In the example, ``learn-nsrr01.tsv`` gets 194 annotations ``arousal_csv`` and ``learn-nsrr02.tsv`` gets 51.

.. code-block:: text

   group        name          start_sec  duration_sec  channels
   arousal_csv  Arousal@@EEG  1687.1     12.6          ['EEG']
   arousal_csv  Arousal@@EEG  1796.2     6.6           ['EEG']

Troubleshooting
---------------

**"Please specify the extension of the text file" or "Unsupported extension"**

Write ``tsv``, ``txt`` or ``csv`` in "Extension" of "Link PSG and Text file".

**"Problem with the file"**

Snooz could not read the text file. Check that it is in the folder of the PSG file, with the name made of the "Prefix", the PSG file name, the "Suffix" and the "Extension", and check "Item separator" and "File encoding".

**"Snooz can not read properly", "the start_sec is not defined by the time format"**

An onset of the text file does not match "Onset time format". The message gives the row. Check the format (see "About the time formats" in "Settings and algorithm details").

**The annotations have the group or the name n/a, or a duration of 0**

The column number of "Group", "Name" or "Duration" is 0 and no value is defined. Write the number of the column, or check "Define a group", "Define a name" or "Define a duration" and write the value.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Link PSG and Text file**

* **"Prefix"** and **"Suffix"**: inserted before and appended after the PSG file name to make the name of its text file (empty by default). For example, with the prefix ``annot_``, the suffix ``_expert1`` and the extension tsv, the text file of ``subject1.edf`` is ``annot_subject1_expert1.tsv``.
* **"Extension"**: ``tsv`` (default), ``txt`` or ``csv``.
* **"Filenames are case sensitive"**: shown checked and greyed in this tool.

**Text File Format**

**Item separator** - Character used to separate columns in the text file (``\t`` by default):
 - ``\t`` for tab
 - ``,`` for comma
 - ``;`` for semicolon

**Number of rows to skip** ("Rows to skip", reserved for the header, default 0).

.. warning::
    Do not include blank rows in the count. Do not include the row containing the column titles.

**Time format** ("Onset and duration") - Define the format used for the annotation onset and duration (onset and duration may use different formats). 
The value must represent the elapsed time from the start of the recording:

    - Number of samples (e.g., 15000) the sampling rate must also be specified ("Samples", with "Sample rate", default 256 Hz).
    - Time in seconds (e.g., 300.5), "Time" with the time format left empty (the default).
    - Time in hours, minutes, and seconds (e.g., 00:05:00), "Time" with the format in "Onset time format" or "Duration time format".

.. note::
    | For time formats using % codes, please refer to the Python strftime directives.
    | For the complete definition see : https://strftime.org/
    
    Examples of string format code for time :
        - %H:%M:%S for 14:30:45
        - %H.%M.%S for 14.30.45
        - %H:%M:%S.%f for 14:30:45.123456
        - %I:%M:%S %p for 02:30:45 PM

    A time is converted to seconds with its hours, minutes and seconds only. The fraction of a second is not kept (01:05:30.250 gives 3930 s).

File encoding ("File encoding", default utf-8) : 
    - UTF-8
    - LATIN-1
    - UTF-16
    - UTF-32
    - ISO-8859
    - ASCII
    - ANSI

**Columns Mapping** ("Column index") - Match the relevant columns from your annotation file to the corresponding Snooz columns listed below (1 is the first column, 0 when the text file does not have the column). The defaults are 1 to 5, in the order of a Snooz .tsv annotation file.

    - Group : The category of the annotation (annotations with different names can be grouped into the same category), e.g. spindle
    - Name: The text label of the annotation, e.g., spindle_a7
    - Onset : The onset of the annotation ("Onset/Center"). Check "Event identified by its center" if the event is identified by its center instead of its onset.
    - Duration : The duration of the annotation
    - Channels : The list of channels on which the annotation occurs, e.g., [C3-A2]. Mark 0 if events are not channel specific (as sleep stage).

A column that the text file does not have gets one value for all the annotations.

* To choose the value, check "Define a group", "Define a name" or "Define a duration", then write it in the field next to it. For example, write spindle as the group when the text file has only spindles.
* A duration written there is in seconds, or in samples when the times are in samples.
* Without a value, the group and the name are n/a, the duration is 0 and the annotations have no channel.

**The modules**

The process of the tool reads the recordings with :ref:`module_psgreader`. :ref:`module_stringmanip` makes the name of the text file of each recording, :ref:`module_eventreader` reads its annotations, and :ref:`module_psgwriter` writes them in the annotation file.

References
----------

The tool has no reference.

Version history
---------------

* v2.1.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.3.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Supports the new optional time elapsed column.
    - Supports different time formats for event duration (just like for event onset).

* v2.3.2 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Fixed parts of the introduction text that kept their own font and a white background.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.3.4 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool.
    - Corrected the introduction: the annotations removed before the import are those with the same group and name, on every channel.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - The “Tool documentation” button opens this page: it was hidden, the link to the page was missing.
    - The “Input Files” step checks the annotation file of each EDF file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. The sleep stages are not checked, since the tool does not need them. At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error. See :ref:`annotation_check`.

.. _Import_Annotations_from_Text:

==============================
Import Annotations from Text 
==============================

Tool to import annotations from a text file (.csv, .tsv, .txt) into the Snooz .tsv annotation file.

Steps
-----------------

**1 - Input PSG Files**

PSG files are mandatory, and the only supported format is .edf. The annotation file to be imported must be saved in the same location as the PSG file.

.. warning::
    The annotation file must **not** have the same filename as the PSG file, otherwise Snooz will attempt to load it as a Snooz .tsv annotation file.
    To prevent processing errors, please specify a **prefix** and/or **suffix** for the annotation file.
    
Select the PSG files for which you want to import additional annotations. You can select multiple files at once.

**2 - Link PSG and Text file**

Specify how the PSG filename links to the annotation filename using a prefix and suffix. 
Define the file extension of the annotation file—TSV, TXT, and CSV formats are supported.
The annotation file to be imported must be saved in the same location as the PSG file.

**3 - Text File Format**
	
Specify the format of the annotation text file.

**Item separator** - Character used to separate columns in the text file :
 - ``\t`` for tab
 - ``,`` for comma
 - ``;`` for semicolon

**Number of rows to skip** (reserved for the header).

.. warning::
    Do not include blank rows in the count. Do not include the row containing the column titles.

**Time format** - Define the format used for the annotation onset and duration (onset and duration may use different formats). 
The value must represent the elapsed time from the start of the recording:

    - Number of samples (e.g., 15000) the sampling rate must also be specified.
    - Time in seconds (e.g., 300.5).
    - Time in hours, minutes, and seconds (e.g., 00:05:00).

.. note::
    | For time formats using % codes, please refer to the Python strftime directives.
    | For the complete definition see : https://strftime.org/
    
    Examples of string format code for time :
        - %H:%M:%S for 14:30:45
        - %H.%M.%S for 14.30.45
        - %H:%M:%S.%f for 14:30:45.123456
        - %I:%M:%S %p for 02:30:45 PM

File encoding : 
    - UTF-8
    - LATIN-1
    - UTF-16
    - UTF-32
    - ISO-8859
    - ASCII
    - ANSI

**Columns Mapping** - Match the relevant columns from your annotation file to the corresponding Snooz columns listed below :

    - Group : The category of the annotation (annotations with different names can be grouped into the same category), e.g. spindle
    - Name: The text label of the annotation, e.g., spindle_a7
    - Onset : The onset of the annotation
    - Duration : The duration of the annotation
    - Channels : The list of channels on which the annotation occurs, e.g., [C3-A2]

**Output**

Annotations will be appended to the Snooz .tsv annotation file for each corresponding PSG file (named after the PSG file).
Any previously saved annotations in the file with the same group and name as the new annotations, on every channel, will be deleted before appending the new data.
	
The columns of the Snooz .tsv annotation file are as follows:
   1. group : The category of the annotation (annotations with different names can be grouped into the same category), e.g. spindle
   2. name: The text label of the annotation, e.g., spindle_a7
   3. start_sec: The onset of the annotation in seconds, e.g., 300
   4. duration_sec : The duration of the annotation in second, e.g., 0.9
   5. channels : The list of channels on which the annotation occurs, e.g., [C3-A2]


Version History
-----------------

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
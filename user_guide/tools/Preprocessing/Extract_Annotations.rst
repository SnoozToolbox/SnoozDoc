.. _Extract_Annotations:

==========================
Extract Snooz Annotations 
==========================

To extract (selected) annotations from EDF(.tsv), Stellate(.sts) or (for CEAMS users) Natus(.ent) and write them in a Snooz .tsv file.

.. warning::

    If you extract annotations from a .tsv file, make sure to add a suffix to the output file to avoid overwriting the original .tsv file that includes all the annotations.

Steps
-----------------

**1 - Input Files**

PSG files including header and events are needed. Start by opening your PSG files (.edf, .sts or .eeg). 

- **European Data Format (EDF)** : 
  
  The annotation file (a .tsv file in the Snooz format) is required with the .edf file. Both files must be saved in the same directory and share the exact same filename.

- **Stellate format (up to version 6.2)** : 
  
  The corresponding .sig file is required with the .sts. Both files must be saved in the same directory and share the exact same filename.

- **NATUS format (version 9.1)** : 
  
  (*CEAMS users only*) The entire NATUS subject folder is required.

For more details on accepted formats, see :ref:`accepted_format`.

**2 - Select Annotations**

Select the annotations to save in the ouput .tsv file for each PSG recordings. 

.. note::

    You can select multiple files from the PSG Files list to display the annotations for more than one file at a time. With no file selected, the annotations of all the files are shown.

**3 - Output Files**

The extracted annotations are written in the same directory as the input file.  
The output file is named as the input file with the suffix defined by the user.

.. warning::

    The time elapsed is only for debug purpose and is not included in the Snooz annotation file format.
    Snooz does not support the time elapsed as part of its annotation file.  
    If you want to use the generated file as annotation file in Snooz, make sure to uncheck the option to add the "Time Elapsed".


Version History
-----------------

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

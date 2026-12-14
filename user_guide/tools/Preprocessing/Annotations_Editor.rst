.. _Annotations_Editor: 

========================
Edit Snooz Annotations
========================

This tool allows you to delete or edit annotations in batches. Useful for making annotations across a cohort more concise. 

.. warning::

    At runtime the annotations in the original files will be overwritten if you ask any change via this tool.
    Make a copy of your annotation files (.tsv, .STS or .ent).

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


**2 - Remove or edit annotations**

The annotations included in your cohort are displayed so you can remove or edit them.
Press 'Export' to display all the changes that will be applied at runtime.

.. note::

    Look at the "Annotations Editor" home page for more information.


Version History
-----------------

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
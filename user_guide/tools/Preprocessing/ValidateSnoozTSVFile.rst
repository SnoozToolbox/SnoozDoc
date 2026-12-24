.. _ValidateSnoozTSVFile:

===============================
Validate Snooz Annotation File
===============================

What it does and what you get
-----------------------------

The ``ValidateSnoozTSVFile`` tool is part of the CEAMS Toolbox and is used to validate the content and structure of Snooz .tsv annotation files. 
It checks the UTF-8 encoding of input files, verifies the column headers, inspects individual rows for correct data types and missing values,
and validates sleep stage annotations. Logs of all validation results are generated for review.

The tool is designed to process multiple files iteratively and produce a separate log for each file.

The tool gives

* one validation report per annotation file, ``<filename>_validation_log.txt``, saved in the chosen folder.

Before you start
----------------

**Annotation files**

Snooz annotation files (.tsv, tab-separated values), one file or a batch. The PSG files are not needed, only the annotation files are checked.

**Expected Column Format**

Each annotation file is expected to have the following five columns, in order:

- ``group`` (str) — category of the annotation (e.g., ``stage``)
- ``name`` (str or int) — label or identifier of the annotation
- ``start_sec`` (float or int) — annotation start time in seconds
- ``duration_sec`` (float or int) — annotation duration in seconds
- ``channels`` (str) — channels to which the annotation applies

A sixth column, ``time elapsed (HH:MM:SS)``, is accepted after them, also written ``time elapsed(HH:MM:SS)`` in the files of earlier versions of Snooz.
A UTF-8 file that starts with a byte order mark (BOM) is accepted.

The expected format is described in :ref:`annotation_file_format`, and the names of the sleep stages in :ref:`sleep_staging_format`.

.. _ValidateSnoozTSVFile_run:

Run it step by step
-------------------

The example checks two annotation files of the NSRR recordings (see :ref:`first_analysis`). ``learn-nsrr01.tsv`` is the file as it is, and ``learn-nsrr02_edited.tsv`` is a copy of ``learn-nsrr02.tsv`` with two errors made on purpose, the sleep stage of line 3 renamed ``4`` and the duration of line 5 left empty.

**1. "Input/Output Files"**

#. In "Annotation files", click "Add files" and choose the annotation files to validate.
#. In "Reports folder", click "Choose" and choose the folder of the validation reports.
#. Click "Run".

.. image:: ./ValidateSnoozTSVFile/vtsv_input_output.png
   :width: 600
   :alt: The step Input/Output Files with the annotation files learn-nsrr01.tsv and learn-nsrr02_edited.tsv and the reports folder
   :align: center

Results
-------

**The validation reports**

``<filename>_validation_log.txt`` : A text file containing the validation results for each input file, saved in the "Reports folder".
The log includes information about encoding, column headers, data types, missing values, and sleep stage annotations.

It says "Validation successful. No issues found." or lists the issues found, numbered.
Each problem gives the line in the file, as a text editor or a spreadsheet numbers it (line 1 is the header), and a description of the problem.

In the example, ``learn-nsrr01_validation_log.txt`` says ``Validation successful. No issues found.``, and ``learn-nsrr02_edited_validation_log.txt`` lists the two errors.

.. code-block:: text

   Validation failed. Issues found:
   1: Line 5: Empty or missing value in column 'duration_sec'
   2: Detected stage value = 4. Please consider renaming stages using the preprocessing tool → Edit Annotations.

Troubleshooting
---------------

**"Detected stage value = 4"**

Sleep stage 4 is not a Snooz stage. Rename it with :ref:`Annotations_Editor`, for example to 3 (N3).

**A report says that the file is not UTF-8, and gives no other issue**

A file that is not UTF-8 gets no other check. Save the file again as UTF-8 (in a text editor such as Notepad++, menu "Encoding"), then validate it again.

**A report lists wrong columns, and no issue of the values or the sleep stages**

A file with wrong columns gets no check of its values and sleep stages. Fix the first row (the column titles, separated by tabs), then validate it again.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Settings**

* **"Annotation files"** (files): a list of the annotation files (.tsv) to validate.
* **"Reports folder"** (log_path): path to the directory where validation log files will be saved.

**Key Features**

- Ensures the file is UTF-8 encoded.
- Validates presence and order of required TSV columns.
- Checks for missing values or empty fields.
- Verifies data types per column (`str`, `int`, `float`).
- Checks for presence of sleep staging annotations (`group == "stage"`).
- Detects unrecognized or discouraged sleep stage labels (e.g., `4`).
- Outputs structured logs for each file in the specified directory.

**Validation Logic**

1. **Encoding Check**: Confirms the file is UTF-8 encoded.
2. **Header Check**: Verifies that the header matches the expected columns exactly.
3. **Row-by-Row Validation**:
   - Ensures each line has the correct number of tab-separated columns.
   - Validates that required fields are present and non-empty.
   - Confirms the correct data types for each field.
4. **Sleep Stage Validation**:
   - Detects if the file includes a `group` labeled ``stage``.
   - Validates stage labels using the predefined dictionary of acceptable values, which is compatible with PSGReader.
   - Detects use of discouraged stage values like ``4``.

The checks run in this order. A file that is not UTF-8 gets no other check, and a file with wrong columns gets no check of its values and sleep stages.

The same checks run in Step ``1 - Input Files`` of the tools (see :ref:`annotation_check`).

**The modules**

The process of the tool checks each annotation file and writes its report with :ref:`module_tsvvalidatormaster`.

References
----------

The tool has no reference.

Version history
---------------

* v0.0.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.
* v2.0.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Supports the new optional time elapsed column.

* v2.0.1 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.0.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool. The introduction lists all the checks of the validation.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - The messages give the line in the file instead of the row of the table, and the check goes on after a line without a group.
    - A UTF-8 byte order mark and the header ``time elapsed(HH:MM:SS)`` of earlier files are accepted.
    - New messages for an empty file, a double quote that is never closed, and sleep stages in a group such as ``Stage``. The files with problems are checked about 10 times faster.

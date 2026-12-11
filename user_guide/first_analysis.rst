.. _first_analysis:

=====================
Your First Analysis
=====================

This page takes you from your files to a first result with Snooz. It uses the example data, so you can follow it before you use your own recordings.

.. contents:: On this page
   :local:
   :depth: 1


1. The files Snooz needs
==========================

Snooz reads each recording from two files.

* The **PSG file** holds the signals (EEG, EOG, EMG...). The main format is EDF (.edf).
* The **annotation file** holds the sleep stages and the other events of the recording (arousals, apneas, artifacts...). For an EDF file, it is a Snooz .tsv annotation file.

The two files have the same name and are in the same folder.

.. code-block:: text

   learn-nsrr01.edf
   learn-nsrr01.tsv
   learn-nsrr02.edf
   learn-nsrr02.tsv

Most tools need the **sleep stages** in the annotation file: they analyse the signals or the events by sleep stage. In the annotation file, the sleep stages are the events of the group ``stage``, named ``0`` (awake), ``1`` (N1), ``2`` (N2), ``3`` (N3), ``5`` (REM) or ``9`` (unscored).

.. note::

   Stellate recordings (a .sig file with its .sts file) and NATUS folders (CÉAMS users only) hold their annotations: they are ready to use. The formats are described in :ref:`accepted_format`.

The words of Snooz:

* **Annotation file**: the file of the annotations of a PSG file, its events and its sleep stages. Its format is described in :ref:`annotation_file_format`.
* **Event group** and **event name**: each annotation has a group (``stage``, ``arousal``...) and a name (``2``, ``arousal_spont``...). The tools select the events by group or by name.
* **Montage** and **channels**: the channels of a PSG file, as the montage of the file shows them. A tool asks for the channels it analyses (an EEG channel, the two EOG channels...).
* **Cohort**: the recordings analysed together in one run. The cohort reports have one row per recording.
* **Step**: a page of a tool. The steps are listed on the left of the tool.
* **Workspace**: a .json file that keeps the settings of a tool, saved with **Save Workspace** and opened with **File** -> **Load workspace**.


2. Prepare your annotation files
==================================

Your PSG files are EDF files (.edf). Their sleep stages and events usually come from the software that scored them, in a format other than the one of Snooz. Find the format of your annotation files in the table, then run the tool of its row first. The tools are in the **Preprocessing** menu.

.. list-table::
   :widths: 50 50
   :header-rows: 1

   * - Your annotation files
     - First tool to run
   * - Sleep stages in a text file, one stage per epoch (.txt, .csv, .tsv)
     - :doc:`Import Sleep Stage Text Vector <tools/Preprocessing/Sleep_Stages_Importer>`
   * - Events in a text file, one event per row (.txt, .csv, .tsv)
     - :doc:`Import Annotations from Text <tools/Preprocessing/Import_Annotations_from_Text>`
   * - Annotations inside EDF+ files
     - :doc:`Import Annotations from EDF+ <tools/Preprocessing/EDF_Annotations_Importer>`
   * - Compumedics ProFusion XML files (such as the NSRR files)
     - :doc:`Convert Annotations from XML <tools/Preprocessing/XML_Converter>`
   * - EDFbrowser annotation files (.txt)
     - :doc:`Convert Annotations from EDFbrowser <tools/Preprocessing/EDFbrowser_Converter>`
   * - DOMINO exports
     - :doc:`Convert Annotations from DOMINOScreen <tools/Preprocessing/DominoScreen_Converter>`
   * - No sleep stages
     - :doc:`Score Sleep Stages with YASA <tools/Preprocessing/YASA_Automatic_Sleep_Scoring>` (automatic sleep staging)

The result is the annotation file of each recording in the Snooz format: a **Snooz .tsv annotation file**, with the name of the EDF file, in its folder. For example, the annotations of ``learn-nsrr01.edf`` are in ``learn-nsrr01.tsv``. The tools of Snooz read and write the annotations in this file.

Then:

* When the sleep stages have other names (W, N1, R, S4...), rename them as in Snooz with :doc:`Edit Annotations <tools/Preprocessing/Annotations_Editor>` (S4 becomes 3, N3).
* Check your annotation files with :doc:`Validate Snooz Annotation File <tools/Preprocessing/ValidateSnoozTSVFile>`. It tells, for each file, whether its format is valid and whether it has sleep stages.
* When you add the files to a tool, Step ``1 - Input Files`` checks them too. A red mark next to a file shows a problem, and pointing at the file tells what to do. See :ref:`annotation_check`.

Annotation files that are already Snooz .tsv annotation files, and Stellate recordings (a .sig file with its .sts file), need no conversion: check them with **Validate Snooz Annotation File**.


3. Get the example data
=========================

The example data are two recordings of the National Sleep Research Resource (NSRR), with their sleep stages and their events.

#. Open **Help** -> **Data Files**, or click **Download example data** on the Home page.
#. Click **Download NSRR Example Files**. On the GitHub page, download the four files of the **Assets** section: ``learn-nsrr01.edf``, ``learn-nsrr01.tsv``, ``learn-nsrr02.edf`` and ``learn-nsrr02.tsv``.
#. Save the four files in the same folder, for example ``Documents/Snooz example``.

.. image:: ./first_analysis/home_start.png
   :width: 700
   :alt: The Home page of Snooz, with New to Snooz? Start here


4. Run a first tool
=====================

**Report Sleep Variables** computes the sleep variables of each recording: the time in each sleep stage, the sleep efficiency, the sleep cycles... It only needs the sleep stages, so it is a good first tool.

#. Open the tool: menu **Processing** -> **Report Sleep Variables**, or type *sleep report* in the search box of the Home page.
#. The first page of the tool describes it and lists its steps. Click **Next**.
#. **1 - Input Files**: click **Add** and select ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``. Snooz reads each PSG file with its annotation file, and lists the files. A file without sleep stages is not added. Select a file to see the information of its subject, then click **Next**.

   .. image:: ./first_analysis/first_run_input.png
      :width: 700
      :alt: Report Sleep Variables, step 1 - Input Files, with the two example files

#. **2 - Events Report** and **3 - Temporal Links** add reports on events (arousals, respiratory events...). They are not needed for a first run: click **Next** twice.
#. **4 - Generate Reports**: click **Choose** next to **Output directory** and select a folder for the reports, for example ``Documents/Snooz example/reports``. Type a **Report prefix**, such as ``first_run``. **Generate the sleep report** is checked.

   .. image:: ./first_analysis/first_run_output.png
      :width: 700
      :alt: Report Sleep Variables, step 4 - Generate Reports

#. Click **Run**. A window shows the file being analysed and the time left.

If a setting is missing, Snooz opens its step, shows it in red and tells what to fix. Fix it, then click **Run** again.


5. Read the result
====================

At the end of the run, a window gives the result: the files done and, for each file that could not be processed, the module that stopped it, why, and what to do.

.. image:: ./first_analysis/first_run_result.png
   :width: 450
   :alt: The window at the end of the run

* The reports are in the output directory: ``first_run.tsv`` is the sleep report, with one row per recording and one column per variable, and ``first_run_info.tsv`` defines each variable. Open them in a spreadsheet application (Excel...). The variables are described in :ref:`sleep_report_info_csv`.
* **Show the log** opens the log of the run, and **Open the log folder** shows the folder of its file. See :ref:`run_log`.


If it does not work
=====================

* Read the window at the end of the run: it tells why a file stopped and what to do.
* Open the log of the run with **Help** -> **Logs** (:ref:`run_log`).
* Check the annotation files with **Validate Snooz Annotation File**.
* Look for your problem in :ref:`troubleshooting`.
* Still stuck? In the log window, **Report this problem** copies the log and opens the feedback form: paste the log into the form.


Next steps
============

* Your own recordings: prepare their annotation files (section 2), then run the tool of your analysis.
* Each tool has **Tool documentation** at the bottom of its page: how to run it, its settings and its results. **New to Snooz?** opens this page.
* **Save Workspace** keeps the settings of a tool, to run it again later or on other files.
* The tools and their categories (Preprocessing, Processing, Postprocessing) are described in :ref:`tools`.

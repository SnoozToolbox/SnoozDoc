.. _tools:

==================
Tools and Apps
==================

This section describes how to use tools or apps available in Snooz.

Launch tools or apps from the menu
==========================================

The tools and apps installed in Snooz are organized into three categories, each accessible directly from the Snooz menu bar:

1. **Preprocessing**: Includes importers, converters, extractors, inspectors, and the artifact detector.
2. **Processing**: Includes sleep reports, event detectors, and EEG spectral power analysis.
3. **Postprocessing**: Includes secondary analyses such as performance evaluation of detected events, review of cohort reports, and tools for visualizing results.

Tools and apps can also be opened from the Snooz Home page:

* Type a few words in the **Search a tool** box (e.g., spindle, EDF, report), then click the tool or app found.
* Click **Browse tools** under a category of **Your analysis workflow** to list the tools of this category.

A new user
-----------

If you are new to Snooz, start with :ref:`first_analysis`: it shows the files Snooz needs and runs a first tool on the example data.

Then begin with the Preprocessing category.
This category includes importers, converters, extractors, inspectors, and the artifact detection tool.
The main goal at this stage is to prepare a cohort that is fully compatible with Snooz. See :ref:`accepted_format` for more details.

Ready for analysis
-----------------------

Once your PSG files are compatible with Snooz, proceed to the Processing category.
This category includes sleep reports, event detectors, and EEG spectral power analysis.

Cohort analysis  
----------------

The Postprocessing category includes secondary analyses, such as performance evaluation of detected events,
table transposition and review of cohort reports, and tools for visualizing the results.

Navigate the step-by-step tool interface
==========================================================

Below is an example of an empty tool to guide you through the interface.

.. image:: ./ToolA_example_edited_small.png
   :width: 700
   :alt: Alternative text    

**1.** Launch the tool from the menu bar or the Home page of Snooz.  

**2.** The Snooz left panel allows you to navigate across views.  
   
   .. note::

      * Home : The Snooz Home page, to search a tool, start with **New to Snooz? Start here** (**Your first analysis**, **Download example data**), browse the analysis workflow, reopen a recent workspace or process, and find help (**Example data**, **Give feedback**, **Check for updates**).
      * Tool : The step-by-step interface for the current tool.
      * Process : The pipeline with the interconnected modules.
      * App : The app currently open. This button is shown only while an app is open; the **X** button next to it closes the app.
  

**3.** The steps panel and the "Previous" and "Next" buttons allow you to navigate through each step of the tool.  

   .. note::

      * The introduction step is the home page of the tool. It describes how to use it. 
      * The number of steps is specific to each tool.
      * Each step describes what the user must define as settings.
      * After pressing **Run**, a step whose settings must be fixed is shown in red (see 5).

**4.** The user can save the workspace (.json file) at any moment. The workspace includes all the settings defined by the user in the current tool.   
   
**5.** Press the **Run** button to run the tool.  
   
   .. warning::  
      
      Before running, Snooz checks the settings of each step in order. At the first step with a setting to fix, Snooz opens the step, shows it in red with the note "Check the settings of this step", and explains what to fix in a message. Fix the setting, then press **Run** again.
      Once the settings of all the steps are valid, Snooz reads the annotation files of Step ``1 - Input Files`` again. When files have a problem that may stop them with an error, a window lists them before the run (see :ref:`annotation_check`).

While the tool runs, a progress window shows the file being analysed and the number of files (e.g., "Analysing file 2 of 10"), the module that is running, the elapsed time and, after the first file, an estimate of the time left.
Snooz is busy until the process is completed. At the end, a window gives the result of the run.

* The files done, and each file that could not be processed, with the module that stopped it, why, and what to do. When the annotation file is the likely cause, **What to do** ends with a link to :ref:`accepted_format`.
* The log file of the run, saved in the Snooz log folder. **Show the log** opens the log of the run, and **Open the log folder** shows its folder (see :ref:`run_log`).

**6.** The buttons at the bottom left of the tool give help.

   * **Feedback** opens the feedback form, to report a problem or suggest an improvement.
   * **Tool documentation** opens the documentation of the tool: how to run it, its settings and its results.
   * **New to Snooz?** opens :ref:`first_analysis`, the same for all the tools.

.. _run_log:

Read the Log of a Run
=======================================

The log of a run tells, for each file, the messages and warnings of the modules. When a file stopped, it tells the module that stopped it, why, and what to do.

* It starts with the result of the run, with its number of files. The run is **Successful** when every file is done, and **Not successful** when a file stopped or the run stopped before the end. In the log window, the result is green or red.
* It ends with a **Summary**, written even when the run stopped. It gives the total time of the run, and one line per file with its number, its result (done or stopped), its time, its name, and the module that stopped it or its number of warnings.

Where to find the log:

* The log of every run is saved as a text file in the Snooz log folder, ``Documents/Snooz/logs`` in the documents of the user. The file is named after the tool, the date and the time (e.g., ``Detect REM events with YASA_2026-12-04_143205_log.txt``).
* To use another folder, go to **File** -> **Settings**, **General Settings**, and click **Choose...** next to **Log folder**. **Default** goes back to ``Documents/Snooz/logs``. If the chosen folder cannot be written at the time of a run (a drive that is not connected), the log is saved in the default folder.
* The menu **Help** -> **Log Folder** shows the log folder, and **Help** -> **Logs** shows the log of the last run. The log window can stay open while you set the tool again.

In the log window, **Show** and **Technical details** are at the left, and the search box at the right. They find the files of a large cohort.

* **Show** keeps only the files of one result. The choices are all the files, the problems (the files stopped and the files with warnings), the stopped files, the files with warnings, and the done files. The number of files shown is written next to it. After a run where a file stopped, **Show the log** in the window at the end of the run shows the problems first.
* **Technical details** adds the modules of each file with their time and the Python error of a stop. At the end of the log, it adds the tool, the versions of Snooz and of its packages, and the start and end times of the run.
* The search box finds words in the log, such as a file name (``learn-nsrr02``), a module (``Event Subdivision``) or words of a message (``no sleep stage``). The case does not matter. Each match is marked, and the number of matches is written inside the box, at its right (e.g., *3 of 14*).
* **Enter** goes to the next match and **Shift+Enter** to the one before, like the arrows inside the box. **Ctrl+F** goes to the search box, and **Esc** or the cross inside the box clears it.
* **Copy** and **Save as...** copy or save the whole log, with the technical details.
* **Save the file list...** saves one row per file in a .tsv file: its result, its number of warnings, its time, and the module that stopped it with why and what to do. Open it in a spreadsheet application to sort and filter the files.
* **Report this problem** copies the log and opens the feedback form. Paste the log into the form, so we can see what happened.

.. _annotation_check:

Check the Annotation Files in the Input Files Step
==================================================

When PSG files are added in Step ``1 - Input Files``, Snooz checks the annotations of each file. For an EDF file, it reads its Snooz .tsv annotation file with the checks of :doc:`Validate Snooz Annotation File <Preprocessing/ValidateSnoozTSVFile>`. For a Stellate or NATUS recording, it checks the sleep stages read from the recording.

.. image:: ./Annotation_check_files.png
   :width: 350
   :alt: The list of PSG files with a mark next to each file, and the Annotation check callout under the list

* A mark next to each file gives its status. A green mark means that the annotations look valid, an amber mark a note (nothing to fix), and a red mark a problem to fix.
* Point at a file to read what was found and, for each problem or note, what to do.
* The **Annotation check** callout under the list counts the files of each mark. It is amber when a file has a problem.
* **Annotation validation report** lists the problems and notes of all the files in a table, with what to do. It reads the annotation files again, so the changes made in them since the files were added are included. **Download as TSV** saves the table for a spreadsheet application.

The problems are, for example, an EDF file without its annotation file, an annotation file that is not in the Snooz format (with the line to correct), no sleep stages, or sleep stages in a group other than ``stage``, such as ``Stage``. The notes are, for example, stage 4 (converted to N3 during the run) and sleep stages written twice (the duplicates are removed during the run).
The format of the annotation file and the names of the sleep stages are described in :ref:`accepted_format`. In the tables of **Annotation validation report** and of the window at **Run**, the **What to do** of these problems ends with a link to the section to read.

The tools that make the sleep stages or do not use them, such as **Score Sleep Stages with YASA**, do not check the sleep stages. In **Detect REM events with YASA**, the sleep stages are checked only for a scored detection (**Scored** in the step of the detector).

When **Run** is pressed and the settings of all the steps are valid, Snooz reads the annotation files again, so the changes made since the files were added are included. When files have a problem that may stop them with an error during the run, a window lists them with what to do.

.. image:: ./Annotation_check_run.png
   :width: 700
   :alt: The window at Run with the problem of a file and what to do

* Click **Cancel** to fix them first, or **Continue anyway** to run with them.
* When no file has a problem, no window is shown and the run starts. The notes do not stop the run, and they stay in the list and in the report.
* The tools that need the sleep stages of every recording, such as the spindle detectors, do not run when a file has no sleep stages. The message names the file.


Load a Workspace for a Specific Tool
=======================================

A workspace can correspond to a tool with some or all of its settings predefined for a specific analysis—including recordings and channel selections.

* To open a previously saved workspace, navigate to the menu **File** -> **Load workspace**, or click **Load a workspace** on the Home page.

* In the file browser window, select the ``.json`` file and click Open.

.. warning::  
   
   The `.json` file includes the Snooz API version (e.g., ``"item_api_version": "3.0.0"``) as well as any package dependencies.  
   Make sure to use a workspace compatible with your installed version of Snooz.  
   If you're continuing an analysis started with an older version of Snooz, the workspace file may be obsolete.  
   As a workaround, simply import the recordings and the corresponding channel selection directly into the tool using the menu from the newly installed version of Snooz. See :ref:`import_file_selection`.

.. _import_file_selection:

Import recordings with corresponding channels
==================================================

Many tools offer the option to import recordings along with their corresponding channel selections, typically in Step ``1 - Input Files``.  
You must first export the file selection in order to be able to import it.

Export file selection
-----------------------

To use the import feature, you must first add your PSG files, select the montage and channels, and define any aliases if needed. 
Then, export the recordings along with their channel selections by clicking the **Export** button in Step ``1 - Input Files``, as shown in the figure below.

.. image:: ./Import_files_channel_selection.png
   :width: 700
   :alt: Alternative text

The user will be prompted to select an existing folder where the file selection will be exported. A confirmation message will indicate whether the export was successful.

Two files will be exported:

- **Snooz-Chan-log-{current date}.txt** : A text file logging the selected channels for each recording.
- **Snooz-Files-{current date}.txt** : A text file used by Snooz to import a predefined list of files along with their corresponding channels.

Tool and App Categories
=============================

.. toctree::
   :maxdepth: 2

   Preprocessing/Preprocessing
   Processing/Processing
   Postprocessing/Postprocessing
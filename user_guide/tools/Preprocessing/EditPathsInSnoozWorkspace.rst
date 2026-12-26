.. _EditPathsInSnoozWorkspace:

===============================
Edit Paths in Snooz Workspace
===============================

What it does and what you get
-----------------------------

This tool helps you update the internal paths in your Snooz workspaces (JSON files) to ensure compatibility across different systems.

A Snooz workspace keeps the paths of the files of a tool (the recordings, the reports). When the recordings move to another computer or folder, the workspace no longer finds them. The tool writes a copy of each workspace with the new folders.

The tool gives

* Updated Snooz workspace files with updated paths, saved in the output folder as ``<name>_<suffix>.json`` (the original files are not changed).

Before you start
----------------

**Input**

 - Snooz workspace files (.json)
 - Paths as plain strings inside the workspace
 - Output folder and suffix for saving modified files

Only the absolute Windows paths (``C:/`` or ``C:\``) and the network paths (``//`` or ``\\``) are found (see `Settings and algorithm details`_).

.. _EditPathsInSnoozWorkspace_run:

Run it step by step
-------------------

The example moves the recordings of a workspace of :ref:`Artifact_Detection` from ``E:/NSRR`` to ``F:/Snooz/NSRR``. The workspace ``E:/NSRR/workspaces/artifact_workspace.json`` has the paths of the NSRR recordings ``E:/NSRR/learn-nsrr01.edf`` and ``E:/NSRR/learn-nsrr02.edf`` (see :ref:`first_analysis`) and of the cohort report ``E:/NSRR/reports/artifact_cohort.tsv``.

**1. "Edit Paths"**

 - Select one or more Snooz workspaces (with .json extension), or choose an entire folder. Click "Add files", or "Add from folders" for all the .json files of a folder. In the example, add ``artifact_workspace.json``.
 - Snooz can batch-process multiple workspaces at once
 - Select a workspace in the list. "Original Paths" shows the folders of its paths, each folder once. Click a folder in "New Paths (To be edited)" and type its new location. The folders not changed yet are shown in orange italics. In the example, ``E:/NSRR`` becomes ``F:/Snooz/NSRR``, and ``E:/NSRR/reports`` stays.
 - A warning is shown if an edited path does not exist
 - Preview all path changes before running the tool or saving the modified files in the select all mode ("Select all")
 - **A warning** is displayed if the exact same path appears in more than one selected workspace. To avoid confusion during path replacement, users must load only workspaces with unique paths.
 - In "New workspaces", write the "Suffix" and choose the "Folder" of the new workspaces. In the example, the suffix ``moved`` and the folder ``E:/NSRR/workspaces``.
 - Select the workspaces to edit in the list, then click "Run".

.. note::
      Please ensure that all intended workspaces **are selected** before running the tool. If no workspaces are selected, the path modifications will not be applied, even if the workspaces are loaded.

.. image:: ./EditPathsInSnoozWorkspace/ep_edit_paths.png
   :width: 600
   :alt: The step Edit Paths with the workspace selected, the folder E:/NSRR edited to F:/Snooz/NSRR, the folder E:/NSRR/reports not changed, the suffix moved and the folder E:/NSRR/workspaces
   :align: center

Results
-------

Updated Snooz workspace files with updated paths, saved in the output folder as ``<name>_<suffix>.json`` (the original files are not changed). Open a new workspace in Snooz to run the tool with the new paths.

In the example, ``E:/NSRR/workspaces/artifact_workspace_moved.json`` has the paths ``F:/Snooz/NSRR/learn-nsrr01.edf`` and ``F:/Snooz/NSRR/learn-nsrr02.edf``, and still ``E:/NSRR/reports/artifact_cohort.tsv``. ``artifact_workspace.json`` is not changed.

Troubleshooting
---------------

**A warning says that some file paths do not exist**

The warning lists the folders of the "New Paths" column that are not found on this computer, for example when the drive of the new location is not connected. Click "Cancel" to fix them, or "OK" to run anyway when the folders exist on the computer that opens the workspace.

**A message asks to select at least one Snooz workspace, to define a suffix or a destination**

Select the workspaces to edit in the list, and fill "Suffix" and "Folder" in "New workspaces". They are required.

**A warning says that some original paths are duplicated across JSON files**

The same path is in more than one selected workspace. Edit these workspaces one at a time (see the warning of the step).

**The new workspace has the old paths**

The workspace was not selected in the list at "Run", or its folders were not edited. Select it and check its "New Paths".

**A workspace shows no path**

Its paths are not absolute Windows paths or network paths (for example a path that starts with ``/`` on macOS or Linux), and they are not found.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Path Adaptation**

  - Automatically updates paths stored in Snooz workspace files when transferring them to a different machine or environment
  - Finds the absolute Windows paths (``C:/`` or ``C:\``) and the network paths (``//`` or ``\\``) written in the workspaces

**System Compatibility**

  - Shows the paths with ``/`` as separator, Windows paths written with ``\`` included
  - Adjusts for changes in directory depth or structure

**The folders shown**

A path to a file, such as ``C:/data/subject1.edf``, is shown as its folder, ``C:/data``. Every path in a folder edited then points to the new folder. For example, if ``C:/data`` becomes ``D:/recordings``, the path ``C:/data/subject1.edf`` becomes ``D:/recordings/subject1.edf``. A subfolder, such as ``C:/data/night2``, is listed and edited on its own.

**New workspaces**

* **"Suffix"** added to the name of each workspace, after ``_`` (empty by default, required).
* **"Folder"** the folder of the new workspaces (empty by default, required).

**Several workspaces**

Edit the workspaces one at a time. Select a workspace in the list, edit its folders, then select the next one. "Select all" then selects all the workspaces and shows their folders together, to check all the changes. It is only a preview. The folders cannot be edited there.

**The modules**

The process of the tool is the module :ref:`module_jsonpatheditormaster`, which replaces the folders in each workspace and saves the new workspace.

References
----------

The tool has no reference.

Version history
---------------

* v2.0.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Initial release of the tool.

* v2.0.1 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.0.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool, including the settings view of the Json Path Editor Master module. The step Setting Step is now named Edit Paths.
    - Corrected the introduction: the paths found are the absolute Windows paths and the network paths, not the relative paths.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
.. _EDFbrowser_Converter:

===========================================
Convert Annotations from EDFbrowser
===========================================

What it does and what you get
-----------------------------

This tool converts EDFbrowser .txt annotation files to Snooz .tsv annotation files. 
In Snooz, annotations are grouped, a feature that does not exist in EDFbrowser. 
This tool allows you to add annotations to the 'stage' and 'art_snooz' groups.
Additionally, you can optionally add any annotation to any group.

.. warning::

    The converted file is written next to the annotation file, with the same name. A .tsv file with that name is replaced.

The tool gives

* for each EDFbrowser file, a Snooz .tsv annotation file with the same name, in the same folder, with the group chosen for each annotation.

Before you start
----------------

**EDFbrowser files**

Annotation files exported from EDFbrowser (.txt). The onset is in column 1, the duration in column 2 and the name (description) in column 3. EDFbrowser has no group, and the channel is part of the name (for example ``spindle@@C3``, see :ref:`EDFbrowser_compatibility`). The first row of the file holds the column titles.

**PSG files**

Not needed. Only the EDFbrowser files are converted.

.. warning::

    Make sure to rename the output file properly.
    In Snooz, the PSG files must have the same name as the annotation files.

    i.e. ``subject1.edf`` and ``subject1.tsv`` **is valid** 
    
    i.e. ``subject1.edf`` and ``subject1_annotation.tsv`` **is not valid**

    Give each EDFbrowser file the name of its PSG file, for example ``subject1.txt`` and not ``subject1_annotation.txt``.

.. _EDFbrowser_Converter_run:

Run it step by step
-------------------

The example converts the EDFbrowser files of the two NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf`` (see :ref:`first_analysis`), ``E:/NSRR/learn-nsrr01.txt`` and ``E:/NSRR/learn-nsrr02.txt``. They hold the annotations of the recordings, tab separated, with the sleep stages named 0 to 5 and the channel after ``@@``.

.. code-block:: text

   Onset    Duration  Annotation
   0        30        0
   380      4         SpO2 artifact@@SaO2
   1572.7   21.5      Hypopnea@@THOR RES

**1. "Input Files"**

Add the .txt annotation files to convert to Snooz .tsv annotation file. Click "Add files" in "Annotation files".
	
Define the column index of each annotation feature in "Columns". The defaults fit EDFbrowser files.

* Event group ("Group") : none in EDFbrowser (0)
* Event name (description label, "Name") : column 3 
* Event onset (starting point, "Onset/Center") : column 1
* Event duration ("Duration") : column 2
* Event channel ("Channel") : none because EDFbrowser includes it in the event name (0)

In "File format", choose the "Separator" of the files ("tab" by default, or "comma"). In the example, the defaults are kept.

.. image:: ./EDFbrowser_Converter/edfb_input.png
   :width: 600
   :alt: The step Input Files with the two EDFbrowser files of the example, the separator tab and the default columns
   :align: center

**2. "Stage Annotation Selection"**

Check all the annotation names that correspond to the sleep stages.  The event group "stage" will be added to those annotations for further analyses in Snooz.

Select a file in "EDFbrowser files" to show its annotation names in "Annotations". In the example, check ``0``, ``1``, ``2``, ``3`` and ``5`` for ``learn-nsrr01.txt``, then click "Apply to all files" to check the same names in all the files.

.. image:: ./EDFbrowser_Converter/edfb_stages.png
   :width: 600
   :alt: The step Stage Annotation Selection with the stages 0, 1, 2, 3 and 5 checked for learn-nsrr01.txt
   :align: center

**3. "Artifact Selection"**

Check all the annotation names that correspond to the artifacts.  The event group "art_snooz" will be added to those annotations for further analyses in Snooz. The page works like "Stage Annotation Selection". In the example, check ``SpO2 artifact`` and click "Apply to all files".

**4. "Event Group Definition"**

Edit the annotation group as you wish.  The default group is EDFbrowser. Double-click a group in "Annotations" to edit it. In the example, the group of ``Hypopnea`` and ``Obstructive Apnea`` is ``respiratory``, then "Apply to all files" gives the groups of ``learn-nsrr01.txt`` to the other file. Click "Run".

.. image:: ./EDFbrowser_Converter/edfb_groups.png
   :width: 600
   :alt: The step Event Group Definition with the groups stage, art_snooz, respiratory and EDFbrowser of the annotations of learn-nsrr01.txt
   :align: center

.. note::
    
    Click "Apply to all files" to convert files in batch. It gives the choices of the selected file to all the files, and "Reset all files" removes them.

Results
-------

**The annotation files**

Each EDFbrowser file gets a Snooz .tsv annotation file with the same name, in its folder. It has the five columns of the Snooz annotation file (``group``, ``name``, ``start_sec``, ``duration_sec``, ``channels``).

* ``group`` is the group of the name, chosen in the steps 2 to 4.
* ``name``, ``start_sec`` and ``duration_sec`` come from the columns of the EDFbrowser file.
* ``channels`` is the channel after ``@@`` in the name. The name keeps ``@@`` and the channel, for EDFbrowser.

In the example, ``E:/NSRR/learn-nsrr01.tsv`` has 1364 annotations ``stage``, 59 ``art_snooz``, 398 ``respiratory`` and 448 ``EDFbrowser``, and ``learn-nsrr02.tsv`` has 1195, 34, 106 and 117.

.. code-block:: text

   group        name                 start_sec  duration_sec  channels
   stage        0                    0.0        30.0          ['']
   art_snooz    SpO2 artifact@@SaO2  380.0      4.0           ['SaO2']
   respiratory  Hypopnea@@THOR RES   1572.7     21.5          ['THOR RES']

Troubleshooting
---------------

**"Add a file to convert in the step '1-Input Files'"**

No file is in "Annotation files". Add the EDFbrowser files.

**"Invalid EDFbrowser files"**

At "Run", Snooz reads each file with the settings of "Input Files" and lists the files it cannot read, with the reason. Check "Separator" and the columns, or remove the file.

**"The file ... cannot be read properly"**

The file cannot be read with the settings of "Input Files", or its rows do not all have the same format. Check "Separator", the columns and the file.

**"Those events were not found"**

"Apply to all files" checked names of the selected file that some files do not have. The window lists them. These files keep their other choices.

**An annotation has the wrong group**

The groups of "Event Group Definition" are given file by file. Select each file and check its groups, or use "Apply to all files".

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Input Files**

* **"Separator"**: "tab" (default) or "comma".
* **"Input format"**: "Time(s)" (default) when the onset and the duration are in seconds, or "Samples" with the "Sample rate" (256 Hz by default).
* **"Personalized header"**: check to keep the read file header, otherwise the header will be replaced with the Snooz header (unchecked by default).
* **"Columns"**: the column of each annotation feature, 1 is the first column, 0 when the files do not have this column. "Group" 0, "Name" 3, "Onset/Center" 1, "Duration" 2 and "Channel" 0 by default. "Name" and "Onset/Center" cannot be disabled. Check "Event identified by its center" if the event is identified by its center instead of its onset. With "Duration" 0, "Fixed duration" gives the duration of all the events (0 when empty).

When "Channel" is 0, the name is split at ``@@``. The text before is the name and the text after is the channel.

**The groups**

Each annotation gets a group, for further analyses in Snooz.

* The annotations checked in "Stage Annotation Selection" get the group stage.
* The annotations checked in "Artifact Selection" get the group art_snooz.
* The other annotations get the group EDFbrowser. You can give them any group in "Event Group Definition".

The names are kept as they are in the EDFbrowser file. A name checked in "Stage Annotation Selection" is not converted to a sleep stage of Snooz. Snooz represents the sleep stages by numbers (see :ref:`accepted_format`), so name the stages with these numbers in EDFbrowser, or rename them after the conversion with :ref:`Annotations_Editor`.

**The modules**

The process of the tool reads each EDFbrowser file with :ref:`module_csvreadermaster`. :ref:`module_dictionary` gives the groups of the file to :ref:`module_defineeventgroup`, :ref:`module_stringmanip` makes the name of the .tsv file, and :ref:`module_tsvwriter` writes it.

References
----------

The tool has no reference.

Version history
---------------

* v2.0.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.1.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Added support for the new optional time elapsed column.

* v2.3.1 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Fixed the TSV Writer module to support an empty list of annotations.
    - Improved validation dialogs using TableDialog.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.3.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool, including the settings view of the Csv Reader Master module.
    - Fixed Select All in the selection steps: with no file selected, it wrote an error in the console.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
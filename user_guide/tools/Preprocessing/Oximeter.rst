.. _Oximeter: 

==========================
Inspect Oximeter channel 
==========================

What it does and what you get
-----------------------------

This viewer allows you to mark invalid sections on the oximeter channel in order 
to generate a valid :ref:`Oxygen_saturation_report_csv` via the tool :ref:`Oxygen_saturation_report`. 
The invalid sections marked are saved as annotations in the annotation file.

The app gives

* the invalid sections of the oximeter channel, saved as events in the annotation file of the PSG file (group ``SpO2``, name ``art_SpO2``).

Before you start
----------------

**The file**

One PSG file at a time, in a format read by Snooz (see :ref:`accepted_format`), with an oximeter channel. For an EDF file, the events are written in its Snooz .tsv annotation file, in the same folder and with the same name.

**Using the invalid sections**

In :ref:`Oxygen_saturation_report`, select the events ``art_SpO2`` of the group ``SpO2`` as non valid sections, so the report leaves them out.

.. _Oximeter_run:

Run it step by step
-------------------

The example inspects the SaO2 channel of the NSRR recording ``learn-nsrr01.edf``, saved with its Snooz .tsv annotation file in ``E:/NSRR`` (see :ref:`first_analysis`).

**Open a PSG file**

To open the Oximeter inspector:

Navigate to the Snooz menu **"Preprocessing" → "Inspect Oximeter channel"**, and click on "Open File" in the left panel of the Viewer.

Select the "Montage" and the label to identify the "Oximeter channel" in the window "Channels selection". A channel named SpO2, Oxy, Osat or Oxymetre is selected for you. Otherwise "Oximeter channel" shows "None", so choose the channel. In the example, choose the montage ``edf`` and the channel ``SaO2``. A window says "File loaded". "Channel Selection", in the left panel, opens the window again to choose another channel.

.. warning::
    
    Please, do not interact with the Snooz interface while the file is loading.

**Mark invalid sections**

To define an invalid section, left-click the mouse and drag to select the period of time the section is invalid.

.. note::
    
    The invalid sections are displayed in red on the oximeter channel. 

The round marker shows the minimum saturation of the signal outside the invalid sections. Exclude additional sections if this minimum looks invalid. Gray sections mark signal discontinuities. Sudden drops in the oximeter signal are typically artifacts and don't reflect true oxygen saturation.

In the example, the signal is not valid from 9 h to the end of the recording (the sensor was removed). Drag from 9 h to the end.

.. image:: ./Oximeter/ox_page.png
   :width: 600
   :alt: The page of the app with the SaO2 channel of learn-nsrr01 and the invalid section from 9 h to the end of the recording in red
   :align: center

**Remove invalid sections**

Two push buttons allow you to delete invalid sections.  

* "Remove new selections" remove all new selections, the ones just created via the Oximeter viewer, and keep the ones saved in the annotation file.
* "Remove all selections" remove all selections, including the ones already saved in the annotation file.

**Save the selections**

To save the selections as annotations in the annotation file, press the "Save File" button in the left panel of the viewer.  
A dialog window will inform the user when the file is saved ("File saved").

Results
-------

The invalid section annotations are defined as

* `group` label SpO2
* `name` label art_SpO2
* `start_sec` start time of the invalid section in seconds elapsed from the beginning of the recording.
* `duration_sec` the duration of the invalid section in seconds.
* `channels` the list of channels on which the section is invalid, e.g., the oximeter channel, such as 'SpO2'.

"Save File" replaces the ``art_SpO2`` events of the group ``SpO2`` of the file by the sections shown. The other annotations are not changed.

In the example, ``E:/NSRR/learn-nsrr01.tsv`` gets one event.

.. code-block:: text

   group  name            start_sec  duration_sec  channels
   SpO2   art_SpO2@@SaO2  32529.0    8391.0        ['SaO2']

Troubleshooting
---------------

**No signal is shown after opening the file**

"Oximeter channel" was "None" in "Channels selection" (the name of the channel is not one the app knows). Click "Channel Selection" in the left panel and choose the oximeter channel.

**A window says "Nothing to save"**

No oximeter channel is selected. Choose it with "Channel Selection".

**Sections saved before are gone**

"Remove all selections" removes the sections already saved, and "Save File" then removes them from the file. Click "Remove new selections" to show again the sections of the file, before saving.

**A window says that the file could not be opened or saved**

The window gives the reason, for example a file that cannot be read or written. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Display**

* The oximeter channel is resampled to 1 Hz for the display. The events are saved in seconds.
* "Min. Saturation (%)" is the lower limit of the saturation axis (0 % by default).
* Overlapping sections are merged, and a section is split at a signal discontinuity.

**The modules**

The app reads the file and writes the events with the PSG reader of Snooz (see :ref:`module_psgreader`).

References
----------

The app has no reference.

Version history
---------------

* v2.0.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.1.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Add minimum saturation line visualization and update instructional text

* v2.3.0 : Distributed with CEAMS package version 7.4.0 — Snooz 1.0.0
    - Improved PSG reader error handling for data-loading failures.

* v2.3.2 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).
    - Made the plot follow the dark theme of Snooz.

* v2.3.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Updated the page and the channel selection dialog to the look of the tool pages: a header with the name of the app, the font sizes of the tools, the plot in a card with the signal in the link color of the theme, and the note in a callout.


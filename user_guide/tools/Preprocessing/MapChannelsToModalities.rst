.. _MapChannelsToModalities:

==========================
Map Channels to Modalities
==========================

What it does and what you get
-----------------------------

A sleep foundation model reads a channel only when its name is in a **channel dictionary**, a list of channel names grouped by modality. This tool makes the channel dictionary of your cohort. It lists the channel names of your recordings that are not in the dictionary yet, suggests a modality for each one, and writes a new dictionary with the names you keep.

The tool writes two files in the output folder.

* ``channel_dictionary.json``, the channel dictionary with the new names. Choose it as the "Channel dictionary" of :ref:`ExportPSGForFoundationModels`.
* ``channel_mapping_report.tsv``, one row per recording, with the channels of each modality.

The tool starts from the dictionary of SleepFM (Thapa et al., 2026). The new dictionary keeps all its names and adds the ones of your cohort. Run the tool again with the next cohort to add its names.

Before you start
----------------

**PSG files**

* **EDF**, the .edf file. Its annotation file is not needed.
* **Stellate**, the .sig and .sts files, with the same filename, in the same folder.
* **NATUS**, the entire subject folder (*CÉAMS users only*).

For more details on the formats, see :ref:`accepted_format`.

**Channels**

You select no channel. The tool reads one montage of each recording and all its channels (see `Settings and algorithm details`_).

**The modalities**

The dictionary of SleepFM has 4 modalities. Each channel name of the dictionary belongs to one of them.

* **BAS**, the brain activity, with the EEG and the EOG (LOC, ROC).
* **RESP**, the breathing, with the oxygen saturation and the heart rate.
* **EKG**, the heart.
* **EMG**, the muscles (chin and legs), with the plethysmography (Pleth).

**After this tool**

Export the recordings with :ref:`ExportPSGForFoundationModels`, with the new dictionary as its "Channel dictionary".

.. _MapChannelsToModalities_run:

Run it step by step
-------------------

The example is a cohort of two NSRR recordings, ``learn-nsrr01.edf`` and ``learn-nsrr02.edf`` (see :ref:`first_analysis`).

**The introduction, "Map Channels to Modalities"**

The introduction lists the steps and the accepted files. Click "Next".

**1. "Files"**

#. In "PSG files", click "Add folders" to add the folders of the cohort, or "Add files" to add PSG files. The callout gives the number of recordings by format. A PSG file that cannot be read is listed under "PSG files not read", with the reason, and is left out.
#. Leave "Channel dictionary" empty to start from the dictionary of SleepFM. To add the names of a new cohort to a dictionary made by this tool, choose this dictionary here.
#. In "Output folder", click "Choose" and choose the folder of the two files. The files with the same names in this folder are replaced.

.. image:: ./MapChannelsToModalities/map_files.png
   :width: 600
   :alt: The step Files with two EDF recordings, the channel dictionary left empty and the output folder
   :align: center

**2. "Channel Names"**

#. "Names not in the dictionary" lists each channel name of the cohort that is not in the dictionary, with the modality suggested for it ("Suggestion"), the number of recordings that have it ("Recordings") and its sample rate. The line under the title counts the names to add to the dictionary and the names "Not used".
#. Check the "Modality" of each name. Keep the suggestion, choose another modality, or choose "Not used" for a channel the model must not read. Point at a name to see the recordings that have it.
#. Check that "Recordings without a modality" is empty. Otherwise, see `Troubleshooting`_.
#. Click "Run".

In the example, the 4 names not in the dictionary are suggested "Not used". POSITION, LIGHT and OX STAT (the status of the oximeter) are not body signals, and PR (the pulse rate) has no close name in the dictionary. If you want the model to read PR, choose RESP, the modality of the heart rate in SleepFM.

.. image:: ./MapChannelsToModalities/map_channel_names.png
   :width: 600
   :alt: The step Channel Names with four names suggested Not used and no recording without a modality
   :align: center

The defaults work for a first run. The suggestions are chosen, and the field "Channel dictionary" is empty.

Results
-------

The two files are written in the output folder.

**channel_dictionary.json**

The channel dictionary, in the format of ``channel_groups.json`` of SleepFM. Each modality lists its channel names, first the names of the dictionary the tool started from, then the new names. A name "Not used" is not added. In the example, PR was given RESP.

.. code-block:: text

   {
       "BAS": ["EOG(L)", "EOG(R)", "EEG", ...],
       "EKG": ["ECG", "EKG", ...],
       "RESP": ["Chest", "ChestDC", ..., "PR"],
       "EMG": ["LEG(L)", "LEG(R)", "EMG", ...]
   }

Choose this file as the "Channel dictionary" of :ref:`ExportPSGForFoundationModels`, and give the same file to the model with the exported files.

**channel_mapping_report.tsv**

One row per recording, in a tab-separated file that opens in a spreadsheet application.

.. list-table::
   :widths: 20 80
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - Column
     - Content
   * - File
     - The PSG file of the recording.
   * - Folder
     - Its folder.
   * - Montage
     - The montage read in the recording.
   * - BAS, EKG, RESP, EMG
     - The channels of each modality of the new dictionary, one column per modality.
   * - Not used
     - The channels the model will not read.
   * - Without
     - The modalities without a channel. The model cannot use such a recording.

In the example, both rows give BAS ``EEG(sec), EOG(L), EOG(R), EEG``, EKG ``ECG``, RESP ``SaO2, PR, AIRFLOW, THOR RES, ABDO RES``, EMG ``EMG``, "Not used" ``POSITION, LIGHT, OX STAT`` and an empty "Without".

Troubleshooting
---------------

**A recording is listed in "Recordings without a modality"**

SleepFM uses a recording only when each modality has at least one channel. "Without" gives the missing modality of each recording, and the callout turns orange. In the example below, the dictionary the tool started from has "EKG" but not "ECG", so both recordings are without EKG.

.. image:: ./MapChannelsToModalities/map_without_modality.png
   :width: 600
   :alt: Two recordings without EKG, with the list Choose a channel under the missing modality
   :align: center

#. Under "2 recordings without EKG", open "Choose a channel". The list gives the channels "Not used" of these recordings, with their sample rate and the number of these recordings that have them.
#. Choose the channel of the missing modality, here ``ECG``. The name gets this modality in "Names not in the dictionary", so all the recordings with this name get it.

.. image:: ./MapChannelsToModalities/map_choose_a_channel.png
   :width: 300
   :alt: The list Choose a channel with the channels Not used, their sample rate and their number of recordings
   :align: center

When the list shows "No channel to choose", these recordings have no channel left for this modality. They will not be exported. Point at a recording to see its file and its channels "Not used".

**A name has the wrong suggestion**

Choose its modality in "Modality". "Use the suggestions" sets every name back to its suggested modality, and replaces all the choices you made.

**The same channel is written in two ways in the cohort**

A channel is found by its exact name, so ``C3-M2`` and ``C3:M2`` are two names. Give each name its modality. The names of the recordings are never changed.

**"Channel dictionary" cannot be used**

A callout under the field gives the reason. Choose another file made by this tool, or leave the field empty to start from the dictionary of SleepFM.

**"No channel can be read in" a PSG file, at "Run"**

Click "Remove all" in "Files", then add the cohort again without this PSG file.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**The montage read in each recording**

The tool reads one montage of each recording and all its channels, as the check box "Automatic selection" of the PSG reader does. The rule comes from sleep technicians and is about the EEG reference.

* A recording with one montage, this montage.
* EDF, the first montage.
* NATUS, the second montage. The first one holds the raw inputs of the amplifier.
* Stellate, the first montage, or the second one when the first has the channel A2-A1 or M2-M1.

**Exact names**

A channel is found in the dictionary by its exact name. Another spelling is another name, added with the modality chosen in "Channel Names". The names are written in the dictionary as they are in the recordings.

**The suggestions**

They come from the names of the dictionary.

* The same name written another way, or without its reference (``C3-LE`` is like ``C3``).
* An EEG electrode of the 10-10 system (``P7``).
* A close name, or most of the names starting with the same letters (``EEG(sec)`` is like the names starting with ``EEG``).
* The position, the light, the battery and the other channels that are not body signals are "Not used".

A name with none of these is "Not used", with the suggestion "No close name".

**The dictionary of SleepFM**

When "Channel dictionary" is empty, the tool starts from ``channel_groups.json`` of SleepFM, copied unchanged from the repository of SleepFM at commit 2bcbae0 (`channel_groups.json <https://github.com/zou-group/sleepfm-clinical/blob/2bcbae04c3592f61352addb7ac3d4193f0a3ca25/sleepfm/configs/channel_groups.json>`_). The file repeats some names. The dictionary written by the tool keeps each name once.

.. list-table::
   :widths: 15 15 70
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - Modality
     - Names
     - Examples
   * - BAS
     - 345
     - ``C3-M2``, ``F4:M1``, ``EEG``, ``EEG(sec)``, ``EOG(L)``, ``EOG(R)``, ``LOC-M2``
   * - RESP
     - 119
     - ``THOR RES``, ``AIRFLOW``, ``Chest``, ``Snore``, ``SaO2``, ``SpO2``
   * - EKG
     - 32
     - ``ECG``, ``EKG``, ``ECG II``, ``ECG L``, ``EKG1``
   * - EMG
     - 187
     - ``EMG``, ``Chin EMG``, ``Chin1-Chin2``, ``LEG(L)``, ``LEG(R)``

**The module**

The files are written by the module :ref:`module_channeldictionarywriter`.

References
----------

Thapa, R., Kjaer, M. R., He, B., et al. (2026). A multimodal sleep foundation model for disease prediction. *Nature Medicine*. https://doi.org/10.1038/s41591-025-04133-4

Version history
---------------

* v0.0.0 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
   - Initial release of the tool.

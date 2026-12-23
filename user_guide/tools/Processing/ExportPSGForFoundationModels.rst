.. _ExportPSGForFoundationModels:

================================
Export PSG for Foundation Models
================================

What it does and what you get
-----------------------------

This tool writes the recordings of a cohort as the files that a sleep foundation model reads. The channels are checked, given the modality of the channel dictionary, then resampled and normalized for the chosen model. The model of this version is SleepFM-1, a multimodal sleep foundation model that predicts diseases from a night of PSG (Thapa et al., 2026).

The tool writes these files in the output folder.

* ``<study ID>.hdf5``, one file per recording, with each of its exported channels at 128 Hz.
* ``channel_groups.json``, the channel names of the exported files by modality. Give it to SleepFM-1 with the files.
* ``export_log.tsv``, one row per recording, with its status and the problems found.
* ``export_exclusions.tsv``, one row per recording or channel left out, with the code of its reason.

Before you start
----------------

**PSG files**

* **EDF**, the .edf file. Its Snooz .tsv annotation file is read for the channels marked as corrupted. Without an annotation file, no channel is marked.
* **Stellate**, the .sig and .sts files, with the same filename, in the same folder.
* **NATUS**, the entire subject folder (*CÉAMS users only*).

For more details on the formats, see :ref:`accepted_format`.

**Channels**

You select no channel. The tool reads one montage of each recording and all its channels, then keeps the channels whose names are in the channel dictionary. SleepFM-1 reads 4 modalities.

* **BAS**, the brain activity (EEG and EOG).
* **RESP**, the breathing.
* **EKG**, the heart.
* **EMG**, the muscles (chin and legs).

A recording is exported only when each of the 4 modalities has at least one channel.

**Channel names**

The model reads a channel only when its name is in the channel dictionary. When your recordings have other names, add them first with :ref:`MapChannelsToModalities`, then choose its new dictionary in "Files".

**Corrupted channels**

The channels marked as corrupted in the annotations are listed in "Manage Channels", to leave them out. They are the channels excluded by :ref:`Artifact_Detection` and the channels marked by :ref:`EEGInspector`. These tools are optional.

.. _ExportPSGForFoundationModels_run:

Run it step by step
-------------------

The example is a cohort of two NSRR recordings, ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, with their Snooz .tsv annotation files (see :ref:`first_analysis`).

**The introduction, "Export PSG for Foundation Models"**

#. In "Foundation model", keep SleepFM-1. The text under the list describes the model. "About the model" gives its modalities, its signals and its reference, and "About the export" says how the missing values and the gaps are handled.
#. Click "Next".

.. image:: ./ExportPSGForFoundationModels/export_intro.png
   :width: 600
   :alt: The introduction with the steps, the accepted files and the foundation model SleepFM-1
   :align: center

**1. "Files"**

#. In "PSG files", click "Add folders" to add the folders of the cohort, or "Add files" to add PSG files. The callout gives the number of recordings by format. A PSG file that cannot be read is listed under "PSG files not read", with the reason, and is left out.
#. Leave "Channel dictionary" empty to use the dictionary of the model, or choose the dictionary made by :ref:`MapChannelsToModalities`.
#. In "Output folder", click "Choose" and choose the folder of the files. A recording exported again replaces its file and its rows.

.. image:: ./ExportPSGForFoundationModels/export_files.png
   :width: 600
   :alt: The step Files with two EDF recordings, the channel dictionary left empty and the output folder
   :align: center

**2. "Manage Channels"**

#. Read the callout at the top. It gives the number of channels that can be exported, the channels marked as corrupted that will be exported, and the recordings that will not be exported.
#. "Names not in the dictionary" lists the channel names that are not exported, with the number of recordings that have them. Point at a name to see these recordings.
#. Check that "Recordings without a modality" is empty. Otherwise, see `Troubleshooting`_.
#. In "Corrupted channels", untick the channels to leave out. "Show" lists the channels of one modality, marked by one author, or with a text in the name of their recording or channel. "Unselect all" and "Select all" apply to the channels shown.
#. In "Flat and clipped channels", keep the defaults. The channels flat for more than 50 % of the recording are left out. The clipped channels are exported, with a warning in the log.
#. Click "Run".

In the example, the 4 names not in the dictionary (LIGHT, OX STAT, POSITION, PR) are not body signals or not read by SleepFM-1, and each recording has the 4 modalities. The channel EEG of ``learn-nsrr02.edf`` is marked as corrupted by Inspect EEG channels. It is ticked, so it is exported.

.. image:: ./ExportPSGForFoundationModels/export_manage_channels.png
   :width: 600
   :alt: The step Manage Channels with four names not in the dictionary, no recording without a modality, one corrupted channel and the flat and clipped choices
   :align: center

The defaults work for a first run. SleepFM-1 and its dictionary are chosen, the corrupted channels are ticked, and only the channels flat for more than 50 % of the recording are left out.

Results
-------

The files are written in the output folder. Each run adds its recordings to the files of the cohort, so a cohort can be exported in several runs into the same folder.

**<study ID>.hdf5**

One HDF5 file per recording exported, named after its study ID. The study ID is the name of the PSG file, with ``_`` for the dots and the spaces (``learn-nsrr01.hdf5``). A second PSG file with the same name in another folder gets ``_2``.

* Each exported channel of the recording is in the file, as its own signal named after the channel. In HDF5 terms, a signal is a "dataset", at the top level of the file (not in a group), as SleepFM reads it. In the example, ``learn-nsrr01.hdf5`` has 10 signals, 4 BAS, 4 RESP, 1 EKG and 1 EMG (see ``channel_groups.json`` below).
* The same channel name in the recordings of a cohort is expected, since each recording has its own file.
* Two channels with the same name in one EDF file are rare. Only the first one is read, with the warning ``DUPLICATE_LABEL``.
* A ``/`` in a name is written ``-``, because HDF5 files use ``/`` to separate their groups.
* The values are standardized (mean 0, standard deviation 1) and stored as float16, in chunks of one window of 5 minutes (38,400 samples), compressed with gzip, as the converter of SleepFM does.
* All the signals of a file have the same length.

The attributes of the file give the study ID, the model (``target_model``), the source of the model and its commit, the sample rate (128), the resampling, the normalization, the PSG file and its format, the start of the exported signals in the recording in seconds (``start_s``), the version of the export and its date. The attributes of each signal give the name of the channel in the recording, its modality, its sample rate in the recording, its unit, the result of the checks (``qc_status``) and the codes of its warnings.

**channel_groups.json**

The channel names of the exported files, by modality, in the format of the channel dictionary. It lists only the names found in the files of the folder. Give it to SleepFM-1 with the files. In the example, it gives BAS ``EEG(sec), EOG(L), EOG(R), EEG``, RESP ``SaO2, AIRFLOW, THOR RES, ABDO RES``, EKG ``ECG`` and EMG ``EMG``.

**export_log.tsv**

One row per recording, in a tab-separated file that opens in a spreadsheet application.

.. list-table::
   :widths: 20 80
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - Column
     - Content
   * - target_model
     - The model (``sleepfm1``).
   * - study_id
     - The study ID, the name of the HDF5 file.
   * - source_file
     - The PSG file.
   * - status
     - ``exported``, ``exported_with_warnings`` (exported, with a warning or a channel left out) or ``excluded`` (not exported).
   * - reason_codes
     - The codes of the problems, separated by ``;`` (see `Settings and algorithm details`_).
   * - windows
     - The number of windows of 5 minutes that SleepFM-1 reads in the file.
   * - duration_s
     - The duration exported, in seconds.
   * - BAS, RESP, EKG, EMG
     - The channels of each modality in the file.
   * - message
     - The problems in words, each one with its channel first.
   * - export_version, exported_at
     - The version of the export and the date of the export.

In the example, both recordings are ``exported_with_warnings``. ``learn-nsrr01`` has 136 windows (40,920 s), with the warnings ``CLIPPING`` (EOG, EMG, ECG and ABDO RES samples at the limits of the range of the header) and ``INVERTED_RANGE`` (AIRFLOW, THOR RES and ABDO RES). ``learn-nsrr02`` adds ``ARTIFACT_HIGH``, for its channel EEG, used although marked as corrupted.

**export_exclusions.tsv**

One row per recording or channel left out, with the columns ``target_model``, ``study_id``, ``level`` (``file`` for a recording, ``channel`` for a channel), ``channel``, ``reason_code``, ``message``, ``value`` and ``threshold`` (the measure and the limit of the check, when there are). In the example, no recording and no channel is left out, so the file has only its header.

Troubleshooting
---------------

**A recording is listed in "Recordings without a modality"**

The model uses a recording only when each of its modalities has at least one channel, so these recordings are not exported. "Without" gives the missing modalities of each recording, the callout of the list turns orange, and the callout at the top says how many recordings will not be exported. In the example below, a dictionary without ``ECG`` leaves both recordings without EKG.

.. image:: ./ExportPSGForFoundationModels/export_without_modality.png
   :width: 600
   :alt: Two recordings without EKG, with the orange callouts
   :align: center

#. Find the name of the channel of the missing modality in "Names not in the dictionary" (here ``ECG``).
#. Give this name its modality with :ref:`MapChannelsToModalities`, then choose its new dictionary in "Channel dictionary" in "Files".

A recording without a channel of this modality cannot be exported. When the missing channel was left out in "Corrupted channels", tick it again.

**A channel marked as corrupted should be exported, or not**

"Marked by" gives the tool that marked each channel of "Corrupted channels", Detect EEG Artifacts or Inspect EEG channels.

* A ticked channel is exported, with the warning ``ARTIFACT_HIGH`` in the log.
* An unticked channel is left out. To leave out every channel of one tool, choose the tool in "Show", then click "Unselect all".

**A recording is "excluded" in export_log.tsv**

``reason_codes`` gives the reason and ``export_exclusions.tsv`` the details.

* ``MISSING_MODALITY_<modality>``, no usable channel for this modality. Add its channel names to the channel dictionary with :ref:`MapChannelsToModalities`, or keep a channel you left out.
* ``TOO_SHORT``, the recording is shorter than one window of 5 minutes once its channels are aligned.
* ``CHANNEL_GROUP_CONFLICT``, a channel name is in another modality in ``channel_groups.json`` of the output folder, written by an earlier run. Choose another output folder, or the channel dictionary of the earlier exports.
* ``VALIDATION_FAILED``, the written file did not pass the loading rules of the model and was deleted. Report the problem with the log (see :ref:`run_log`).

**A channel is missing from a file**

``export_exclusions.tsv`` lists the channels left out, with the reason (a flat or clipped channel beyond the share of "Flat and clipped channels", a corrupted channel unticked, missing values).

**A recording is shorter in the file than in the PSG file**

After a gap of more than 30 s, only the longest part of the recording is exported. The channels are also cut to their common part. ``message`` gives the time left out, and ``start_s`` in the file gives where the exported signals start.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Flat and clipped channels**

The module "Channel Checks" checks the channels that no artifact detection has analysed, such as the ECG, the EMG or the breathing.

* **"Leave out the channels flat for more than"**, 50 % of the recording, ticked by default. The recording is cut into windows of 30 s. A window is flat when the signal barely moves in it, with less than 1 % of the variation of the most active windows of the channel. The share of the flat windows is the "% of the recording".
* **"Leave out the channels clipped for more than"**, 20 % of the samples, not ticked by default. A signal is clipped when it goes beyond the range that the device or the file can record, so its peaks stay at the edge of this range. In an EDF file, the edge is the range written in its header. In the other files, it is the lowest or the highest value of the channel.
* A channel flat for more than 5 % of the recording, or clipped for more than 1 % of its samples, gets a warning in the log, even when it is exported.
* The values of some channels change by steps and often stay the same for minutes, such as the SpO2, the heart rate, the body position or the light. They would look flat or clipped while they are normal, so they are not checked. A channel is taken as such when most of its consecutive samples are equal.

**Missing values and gaps**

* A run of missing values of up to 1 s in a channel is filled by linear interpolation. A longer run leaves the channel out.
* A recording paused and started again has several parts. A gap of up to 30 s between two parts is filled by linear interpolation.
* After a longer gap, only the longest part of the recording is exported. The log gives the time left out.
* Nothing is padded. The start of the exported signals in the recording, in seconds, is written in the file (``start_s``).

**The channel dictionary**

* A selected channel is exported when its exact name is in the channel dictionary, with the modality given there. Another spelling of a name is another name.
* The names are kept, except a ``/``, written ``-`` in the exported files.
* Give the model the same dictionary, since it finds the modality of a channel by its name.
* An empty "Channel dictionary" uses the dictionary of SleepFM. Its names are described in :ref:`MapChannelsToModalities`.

**Signals for SleepFM-1**

* Each channel is resampled to 128 Hz. When the rate goes down, a zero-phase Butterworth low-pass filter of order 4 at the new Nyquist frequency is applied first. Then the samples are linearly interpolated onto the new time points.
* Each channel is standardized over the whole recording, to a mean of 0 and a standard deviation of 1 (only the mean is removed from a channel with a standard deviation of 0).
* A channel recorded at a lower rate than the fastest channel of its file can differ slightly from the converter of SleepFM. That converter first raises such a channel to the fastest rate, then resamples it to 128 Hz.
* The channels of a recording are cut to their common part, from the latest start to the earliest end. A cut of more than 5 minutes gives the warning ``TRIMMED``.
* SleepFM-1 reads the signals in windows of 5 minutes, from the start of the file. The last minutes that do not fill a window are not read.
* SleepFM-1 reads the flat and the clipped channels as the others. Leave them out in "Manage Channels".

**Reason codes**

.. list-table::
   :widths: 30 70
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - Code
     - Meaning
   * - FLATLINE
     - The channel is flat for a share of the recording (a warning, or left out beyond the share of "Flat and clipped channels").
   * - CLIPPING
     - A share of the samples is at the edge of the range (a warning, or left out beyond the share of "Flat and clipped channels").
   * - NAN_RUN
     - Missing values over 1 s in a row. The channel is left out.
   * - DISCONTINUOUS
     - The recording has several parts. Only the longest one is exported after a gap of more than 30 s.
   * - ARTIFACT_HIGH
     - The channel is marked as corrupted in the annotations. It is left out when it is unticked in "Corrupted channels". Otherwise, a warning.
   * - INVERTED_RANGE
     - In the EDF header, the physical minimum is above the maximum (a warning).
   * - DUPLICATE_LABEL
     - Several channels of the EDF file have the same label. Only the first one is read (a warning).
   * - NONINTEGER_FS
     - The sample rate is not a whole number (information).
   * - MISSING_MODALITY_<modality>
     - No usable channel for this modality. The recording is not exported.
   * - TOO_SHORT
     - The recording is shorter than one window of the model once its channels are aligned. It is not exported.
   * - NAN_AFTER_RESAMPLING
     - The channel has missing values after the resampling. It is left out.
   * - NOT_IN_MODEL
     - The channel is in a modality of the channel dictionary that the model does not read. It is left out.
   * - NAME_CHANGED
     - The name of the channel has a ``/``, written ``-`` in the file (information).
   * - TRIMMED
     - The alignment of the channels cut more than 5 minutes at the start or the end (a warning).
   * - VALIDATION_FAILED
     - The written file did not pass the loading rules of the model and was deleted.
   * - CHANNEL_GROUP_CONFLICT
     - A channel is in another modality in ``channel_groups.json`` of the output folder. The recording is not exported.

**The process**

The tool runs these modules for each recording.

#. :ref:`module_psgreader` reads one montage and all its channels ("Automatic selection").
#. :ref:`module_channelchecks` checks the channels (gaps, missing values, flat and clipped channels, EDF header).
#. :ref:`module_applychannelmapping` keeps the channels of the channel dictionary and leaves out the corrupted channels unticked.
#. :ref:`module_resample` resamples each channel to 128 Hz ("Linear interpolation").
#. :ref:`module_rescalesignal` standardizes each channel.
#. :ref:`module_foundationmodelexport` writes the file of the recording, checks it with the loading rules of the model, and updates the files of the cohort.

References
----------

Thapa, R., Kjaer, M. R., He, B., et al. (2026). A multimodal sleep foundation model for disease prediction. *Nature Medicine*. https://doi.org/10.1038/s41591-025-04133-4

Version history
---------------

* v0.0.0 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
   - Initial release of the tool.

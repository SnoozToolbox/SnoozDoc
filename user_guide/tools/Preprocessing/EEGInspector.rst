.. _EEGInspector: 

=======================
Inspect EEG channels
=======================

What it does and what you get
-----------------------------

**EEG Inspector** is an interactive app for visually inspecting EEG data and creating artifact annotations for further analysis in Snooz.  
With the EEG Inspector, you can easily mark non-brain channels, bad channels, and noisy epochs to generate reliable annotations for preprocessing.

The tool works in several simple steps:

1. **Open your EEG file** and select a montage.
2. **Select non-brain channels** to mark them for exclusion.
3. **Mark fully artifact channels** via visual inspection.
4. **Inspect and mark noisy epochs** by segmenting your data.
5. **Review the Power Spectral Density (PSD)** of the cleaned signal.
6. **Save your annotations** for use in Snooz or other analysis tools.

The app gives

* the annotations of the non-brain channels, the bad channels and the bad epochs, written in the annotation file of the opened file;
* the PSD of the cleaned signal, saved next to the input file as ``{filename}_PSD.png``.

Before you start
----------------

**The file**

One EEG or PSG file at a time, in a format read by Snooz (see :ref:`accepted_format`). For an EDF file, the annotations are written in its Snooz .tsv annotation file, in the same folder and with the same name.

.. warning::

   The EEG Inspector currently supports only **continuous EEG signals**.  
   If your signal is discontinuous, you will see an error.  
   Support for discontinuous signals will be added in a future release.

**Using the annotations**

Tools such as :ref:`Artifact_Detection` exclude the bad channels and the bad epochs when their annotations are selected in "Non valid events".

.. _EEGInspector_run:

Run it step by step
-------------------

The example inspects the NSRR recording ``learn-nsrr01.edf``, saved with its Snooz .tsv annotation file in ``E:/NSRR`` (see :ref:`first_analysis`).

**Open your EEG file**

To open the EEG Inspector in Snooz:

* Navigate to **"Preprocessing" → "Inspect EEG channels"**.

Then, use the "Choose" button to select your EEG file.

* After opening, select the appropriate montage in the window "Montage selection".
* A table will list all available channels.

**Select non-brain channels**

The app may automatically suggest common non-brain channels.

* For **128-channel** and **256-channel** montages, face and peripheral electrodes are pre-selected automatically when channel names are recognized.
* Keyword-based sensors (for example EOG, EMG, ECG) are also suggested when their channel names match known patterns.
* If the suggested selection is not correct, you can **uncheck** any channels or **check** the correct ones manually.
* Mark channels such as EOG, EMG, ECG, or other sensors that should be excluded.
* Click "Confirm Selection" when done, then "Next", or click "Skip" if you don’t need to remove any channels.

In the example, all the channels except ``EEG`` and ``EEG(sec)`` are suggested. Keep them, click "Confirm Selection", then "Next".

.. image:: ./EEGInspector/ei_channels.png
   :width: 600
   :alt: The first page of the app with learn-nsrr01.edf and the suggested non-brain channels checked, all except EEG and EEG(sec)
   :align: center

Wait for the data to load.

.. warning::
    
    Do not interact with the Snooz interface while the file is loading.

.. note::

   For visualization only, signals are resampled to 256 Hz or 200 Hz (depending on the original sampling rate) and low-pass filtered at 100 Hz. This does **not** modify your original data.

**Mark fully artifact channels**

Once the data loads, a scrolling EEG viewer will open.

* Click channels in the plot to mark them as **fully artifact** — they will appear in **red**.
* Use the **→** and **←** keys to scroll horizontally.
* Press **+** or **-** to adjust amplitude scaling.
* Hold **Shift** + **→** to scroll faster.
* For more shortcuts, press "Help" next to "Back", or **?** on the plot.

.. note::

   For long sleep files, scrolling may have a small delay — please be patient.

When finished, click "Next". In the example, no channel is marked.

.. image:: ./EEGInspector/ei_bad_channels.png
   :width: 600
   :alt: The second page of the app, the whole night of the channels EEG and EEG(sec), none marked
   :align: center

**Inspect and mark noisy epochs**

Your data will be automatically divided into epochs:

* If your file is **over 1 hour**, you can choose **20 min** or **60 min** epochs in "Size of sliding windows".
* If under 1 hour, you can choose **10 s** or **30 s** epochs.

Select the desired epoch length, click "Apply", and inspect the segments.

* Click on a noisy epoch to mark it — it will turn **red**.
* On the whole recording, right-click on the signal view to display 30-second windows.

Click "Next" when finished. In the example, keep "60 minutes - display whole recording" and mark the epochs 9 and 10, at the end of the night, where the signals are noisy.

.. image:: ./EEGInspector/ei_epochs.png
   :width: 600
   :alt: The third page of the app with epochs of 60 minutes, the epochs 9 and 10 marked in red
   :align: center

**Review the PSD**

In the final step, the app shows the **Power Spectral Density (PSD)** of the cleaned data.

* Check the PSD to confirm that your signal is clean.
* The page reminds you that any previous EEG Inspector annotations will be replaced with the new ones when you save.

If satisfied, click "Save".

.. image:: ./EEGInspector/ei_psd.png
   :width: 600
   :alt: The last page of the app with the PSD of the channels EEG and EEG(sec) without the bad epochs, up to 62 Hz
   :align: center

Results
-------

**Save annotations**

Annotations are always written to the **opened EEG / PSG file** (the same file you selected at the start).

* Press "Save" — a dialog confirms that the EEG Inspector events were saved.
* Any previous EEG Inspector annotations are **replaced** with the new ones.
  Only events with ``group`` ``art_inspector`` and names ``non_brain``, ``art_channel``, or ``art_epoch`` are removed and rewritten.
  Other annotations in the file are left unchanged.
* At the same time, the PSD of the cleaned signal is saved next to the input file as ``{filename}_PSD.png``,
  where ``{filename}`` is the input file name without its extension (shown at the top left of the app).

Annotations are saved as: 

* `group`: `art_inspector`
* `name`: `non_brain`, `art_channel` or `art_epoch`
* `start_sec`: start time in seconds
* `duration_sec`: duration in seconds
* `channels`: list of affected channels

A ``non_brain`` or ``art_channel`` event lasts the whole recording, one event per channel. An ``art_epoch`` event is written for each EEG channel kept. Epochs of 60 minutes are saved as epochs of 20 minutes.

In the example, the dialog says "EEG Inspector events saved.", and ``E:/NSRR/learn-nsrr01.tsv`` has 12 ``non_brain`` events (one per non-brain channel, 40920 s each) and 12 ``art_epoch`` events (6 epochs of 20 minutes from 32400 s, on ``EEG`` and ``EEG(sec)``). ``E:/NSRR/learn-nsrr01_PSD.png`` is written.

.. code-block:: text

   group          name                 start_sec  duration_sec  channels
   art_inspector  non_brain@@ECG       0.0        40920.0       ['ECG']
   art_inspector  art_epoch@@EEG       32400.0    1200.0        ['EEG']

Your EEG data is now ready for reliable further processing in Snooz.

Troubleshooting
---------------

**An error says that the signal is discontinuous**

The app supports only continuous EEG signals (see "Before you start").

**The bad channels or epochs saved before are not shown**

The app does not display the EEG Inspector events already saved in the file (the warning of the pages). Mark them again: "Save" replaces them.

**An art_epoch event lasts less than its epoch**

When the last epoch of the recording is incomplete, one bad epoch can be saved with the duration of this last epoch (120 s instead of 1200 s in the example, for the epoch at 33600 s). Check the ``art_epoch`` events in the annotation file and correct the duration with :ref:`Annotations_Editor` if needed.

**Scrolling is slow**

For long sleep files, scrolling may have a small delay. Use the epochs of 60 minutes to see the whole recording.

**The app stopped with an error**

The window gives the reason, for example a file that cannot be read. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Display**

* For visualization only, the signals are resampled to 256 Hz or 200 Hz and low-pass filtered at 100 Hz.
* A recording over 1 hour is shown whole, with epochs of 60 minutes ("60 minutes - display whole recording") or 20 minutes. A shorter recording is shown with epochs of 10 or 30 seconds.

**The PSD**

The PSD is computed on the epochs kept, without the bad channels and the bad epochs, up to 62 Hz (multitaper method of MNE-Python). Epochs of 60 minutes are cut into epochs of 20 minutes for the PSD, and the bad epochs follow.

**The modules**

The app reads the file with the PSG reader of Snooz (see :ref:`module_psgreader`), shows the signals with MNE-Python [1] and writes the events in the annotation file of the opened file.

References
----------

[1] Gramfort, A., Luessi, M., Larson, E., Engemann, D. A., Strohmeier, D., Brodbeck, C., Goj, R., Jas, M., Brooks, T., Parkkonen, L., & Hämäläinen, M. (2013). MEG and EEG data analysis with MNE-Python. *Frontiers in Neuroscience, 7*, 267. https://doi.org/10.3389/fnins.2013.00267

Version history
---------------

* v2.2.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Initial release of the tool.
    
* v2.3.0 : Distributed with CEAMS package version 7.4.0 — Snooz 1.0.0
    - Improved PSG reader error handling for data-loading failures.

* v2.4.2 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Automatic non-brain channel suggestions for 256-channel EGI / GSN HydroCel montages.
    - Annotations are always saved to the opened input file.
    - Previous ``art_inspector`` annotations are always replaced on save.
    - Automatic export of the cleaned PSD as ``{filename}_PSD.png`` next to the input file.
    - Minor UI updates on the first step.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.4.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Updated the pages and the montage selection dialog to the look of the tool pages: a header with the name of the app, the font sizes of the tools, the instructions with bullets and the warnings in callouts.
    - The plots have the look of the tool pictures on the light and dark themes (Snooz font, theme colors, bad channels and epochs in red). The PSD picture saved next to the input file has the same look, in the light theme colors.
    - The **Help** button of the plot is replaced by a **Help** button next to **Back**, which opens the keyboard shortcuts and mouse actions in a dialog.
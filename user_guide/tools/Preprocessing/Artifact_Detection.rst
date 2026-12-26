.. _Artifact_Detection:

=====================
Detect EEG Artifacts
=====================

What it does and what you get
-----------------------------

Use **Detect EEG Artifacts** to mark segments containing artifacts on individual
EEG channels. Snooz saves these annotations without changing the original EEG
samples.

- **Detect artifacts and automatically exclude EEG channels**

  You can detect artifacts and mark entire channels for exclusion in a single run. In "Output Files", select "Export cohort report", choose a TSV file and enable "Automatically exclude highly corrupted channels". The report includes statistics for excluded channels, so you can review each decision without running the detectors again.

- **Detect artifacts only**

  To mark individual artifacts without excluding entire channels, leave "Automatically exclude highly corrupted channels" unchecked. You can still export the cohort report to review signal quality.

See `Automatic channel exclusion`_, `Results`_ and `Running detection again`_.

**Types of artifacts**

* **Flatline** : Segments of low power, flatlined signal.
* **High Frequency burst** : Segments with a burst of high frequency power (>25 Hz).
* **Persistent Noise** : Segments with high frequency noise (>25 Hz).
* **Power Line Contamination** : Segments corrupted by 50 or 60 Hz power.
* **Baseline Variation (Breathing)** : Segments with high power in the low frequency band (<0.4 Hz).
* **Muscle artifact [1]** : Segments with burst of activity in the frequency band 20.25-32 Hz, detected using EEG spectral analysis with optional EMG signal enhancement for improved accuracy.

The tool gives

* the artifact events, added to the annotation file of each PSG file, one event per artifact and channel;
* optionally, a cohort report (one row per recording and selected EEG channel) and one artifact characteristics file per recording, each with its ``_info.tsv`` file that defines its columns.

Before you start
----------------

**PSG files**

- **European Data Format (EDF)** : 
  
  The annotation file (a .tsv file in the Snooz format) is required with the .edf file. Both files must be saved in the same directory and share the exact same filename.

- **Stellate format (up to version 6.2)** : 
  
  The corresponding .sig file is required with the .sts. Both files must be saved in the same directory and share the exact same filename.

- **NATUS format (version 9.1)** : 
  
  (*CEAMS users only*) The entire NATUS subject folder is required.

For more details on accepted formats, see :ref:`accepted_format`.

.. warning::

    Make sure your annotation files are valid before running the tool.
    Review the "Annotation validation report" in "Input Files" to identify
    any issues. See :ref:`annotation_check` for details.

**Channels**

The EEG channels to analyze, and an EMG channel when there is one (the muscle detector uses it, see `Muscle Artifact Detector`_).

**Sleep stages**

The detection runs in the sleep stages selected in "Stage Selection". For recordings without sleep staging, select "Unscored".

.. note::

    We recommend running artifact detection separately for **NREM sleep**,
    **REM sleep** and **wakefulness**. Grouping stages with similar EEG power
    distributions helps the detectors estimate thresholds more accurately.

    Some detectors fit a three-component Gaussian mixture model (GMM) to
    the distribution of log-transformed EEG power. They use the mean and
    standard deviation of the main component to set the detection threshold.

    Choose one of the two threshold sets in "Stage Selection", then
    adjust individual detector thresholds as needed.

.. warning::
    Make sure to use different annotation groups or names to avoid confusion when running artifact detection twice.
    The default labels reflect the selected sleep stages and the chosen set of default values.

.. _Artifact_Detection_run:

Run it step by step
-------------------

The example detects the artifacts of the channels ``EEG`` and ``EEG(sec)`` of the two NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, saved with their Snooz .tsv annotation files in ``E:/NSRR`` (see :ref:`first_analysis`), in the NREM stages, with the defaults of the tool.

**1. "Input Files"**

Start by opening your PSG files (.edf, .sts or .eeg). Click "Add files" or "Add folders". Each file gets the mark of the check of its annotation file, and "Annotation check" under the list sums it up (see :ref:`annotation_check`).

Select the channels to analyze and assign the **EEG** and **EMG** aliases
for each recording. Enter ``NA`` for EMG if no EMG channel is available.
The muscle detector can still use its EEG-only criterion. 

To fill an alias, select a file in "PSG files", tick its channels in "Channels", highlight the channel labels and click the button ">" of the alias. The channels of an alias are separated by ``;``. In the example, tick ``EEG``, ``EEG(sec)`` and ``EMG`` for each file, then the "EEG" alias is ``EEG;EEG(sec)`` and the "EMG" alias is ``EMG``.

.. image:: ./Artifact_Detection/da_input_files.png
   :width: 600
   :alt: The step Input Files with the two NSRR recordings, the channels EEG, EEG(sec) and EMG ticked, and the EEG and EMG aliases filled
   :align: center

**2. "Filter EEG signals"**

The user must define the bandwidth of the bandpass filter and can optionally add a power-line notch filter.

Filters are applied to the EEG signals prior to running the detectors to focus on the relevant frequency bands for artifact detection. 
The original signals stored in the PSG files remain unchanged; only the filtered signals are used internally by the detectors.

The defaults ("Low cutoff" 0 Hz, "High cutoff" 100 Hz, no notch filter) work for a first run. The high cutoff must be below half the sampling rate of the channels. At "Run", a higher value is lowered by the tool, with a message (see `Troubleshooting`_). In the example, the channels are sampled at 125 Hz and the high cutoff becomes 61 Hz.

**3. "Non valid events"**

Select existing annotations to exclude bad epochs or previously identified bad
channels from the analysis. Bad epochs exclude time intervals across channels,
whereas bad channels exclude the affected channels from analysis. Bad channels
and bad epochs created by the "Inspect EEG Channels" app (see :ref:`EEGInspector`) have the annotation
group ``art_inspector`` and the names ``art_channel`` and ``art_epoch``,
respectively.

Channels previously excluded by this tool have annotations with
``group = art_snooz_channel`` and ``name = art_snooz_channel``. Select these
annotations to skip the excluded channels; leave them unselected to reassess
the channels. See `Running detection again`_.

In the example, nothing is selected.

**4. "Stage Selection"**

Select the stages in which to **detect** artifacts. For recordings without
sleep staging, select "Unscored". Choose "Set 1, for NREM sleep" for NREM sleep, Awake
or Unscored, or the more sensitive "Set 2, for REM sleep" for REM sleep. Choosing a set
resets the thresholds for all detectors. Choose the set before making
individual adjustments in the next step. The page shows the thresholds of the two sets (see `Default thresholds`_).

In the example, keep the defaults, ``N1``, ``N2`` and ``N3`` with "Set 1, for NREM sleep".

.. image:: ./Artifact_Detection/da_stage_selection.png
   :width: 600
   :alt: The step Stage Selection with N1, N2 and N3 checked and Set 1 for NREM sleep
   :align: center

**5. "Detectors Settings"**

Select the detectors to run. Use a common annotation group and name if
you want to identify contaminated time regardless of the detector, or
set separate labels on the individual detector pages to distinguish them.
The suggested common label, such as ``art_snooz_set1_NREM``, identifies the
threshold set and stages, not any manual adjustments. Change it if you want
to keep results from different runs. Choose the local power line frequency
(50 or 60 Hz) for the power line detector.

Open a detector's page to adjust its thresholds. The pages "Flatline", "High Frequency Burst", "Persistent Noise", "Power Line Contamination", "Baseline Variation" and "Muscular Artifact" are under "Detectors Settings" in the steps column. To detect fewer artifacts,
lower the flatline threshold or raise the other detectors' thresholds.
See `Flatline Detector`_ and the next sections for the individual criteria.

In the example, keep the six detectors, the common group and name ``art_snooz_set1_NREM`` and 60 Hz.

.. image:: ./Artifact_Detection/da_detectors.png
   :width: 600
   :alt: The step Detectors Settings with the common group and name art_snooz_set1_NREM and the six detectors checked
   :align: center

**6. "Output Files"**

Choose "Export cohort report", "Export artifact characteristics", both
or neither. Snooz saves event annotations even when both reports are off.
To enable `Automatic channel exclusion`_, select "Export cohort report"
and choose a TSV file.

The number of hours and sleep cycles reported as separate columns in the cohort report are set in "Hours and Cycles", and the sleep cycles in "Sleep Cycles" (see `Settings and algorithm details`_).

In the example, check "Export cohort report" and choose ``E:/NSRR/artifact_cohort.tsv``, check "Export artifact characteristics" and "Automatically exclude highly corrupted channels" with its defaults. Click "Run".

.. image:: ./Artifact_Detection/da_output_files.png
   :width: 600
   :alt: The step Output Files with the cohort report E:/NSRR/artifact_cohort.tsv, the artifact characteristics and the automatic channel exclusion checked
   :align: center

Results
-------

For retained channels, Snooz saves individual artifact detections. For
automatically excluded channels, it saves a channel exclusion annotation
instead and omits individual detections from the artifact characteristics
report. The cohort report includes statistics calculated before this filtering.

In the example, the run added 52 artifact events to ``learn-nsrr01.tsv`` (30 on ``EEG``, 22 on ``EEG(sec)``) and 51 to ``learn-nsrr02.tsv`` (31 on ``EEG``, 20 on ``EEG(sec)``), with the group and name ``art_snooz_set1_NREM``. The cohort report has 4 rows, with an artifact percentage of 0.9 to 1.6 % of the analyzed time, and no channel excluded.

Event annotations
~~~~~~~~~~~~~~~~~

Snooz writes detected events to the recording's annotation file. Use the group
and name configured in "Detectors Settings" to identify the artifact
annotations in the file.

For a newly excluded channel, Snooz writes one annotation from the start
of the first signal segment to the end of the last, unless an exclusion
annotation already exists. Its group and name are both
``art_snooz_channel``. This pair is reserved and cannot be used for
individual artifacts. See `Running detection again`_ for how existing channel
exclusions are handled.

Cohort report
~~~~~~~~~~~~~

The selected TSV file contains **one row per recording and selected EEG
channel**. Use it to review the detection settings, exclusion criteria,
analyzed time, artifact duration and percentage, and summary measures of
artifact amplitude and duration. Results include totals and breakdowns
by stage, sleep cycle and hour. Hour 1 starts at the first scored stage
in cycle 1, or the first scored stage if cycle 1 has none.

Snooz calculates these statistics **before** removing individual detections
from newly excluded channels. You can therefore check why a channel was excluded.
New results are appended, even when you repeat a recording. Choose a new
file if the columns change, for example after changing the reporting limits.

See the :ref:`EEG artifact cohort report dictionary <artifact_cohort_info>`
for column definitions. For example

* filename is the recording filename without path and extension.
* chan_label is the label of the channel.
* total_artifact_percent is the percentage of analyzed time covered by detected artifacts, over the entire analyzed recording and all selected stages; empty when analyzed time is zero.
* channel_excluded is True if any selected stage reaches the threshold overall or in any selected cycle, False otherwise. Blank when disabled or no selected period is analyzable.

.. code-block:: text

   filename      chan_label  total_analyzed_sec  total_artifact_sec  total_artifact_percent  channel_excluded
   learn-nsrr01  EEG(sec)    19470.0             169.49              0.87                    False
   learn-nsrr01  EEG         19470.0             170.24              0.87                    False
   learn-nsrr02  EEG(sec)    17850.0             172.0               0.96                    False
   learn-nsrr02  EEG         17850.0             288.0               1.61                    False

.. toctree::
   :hidden:

   Artifact_Detection/artifact_cohort_info
   Artifact_Detection/artifact_characteristics_info

Artifact characteristics report
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Each ``<recording>_artifacts.tsv`` contains **one row per retained artifact
segment on one channel**. It includes

* **Identification** group, name, and channel.
* **Timing and context** start time, duration, and sleep stage and cycle at
  onset.
* **Amplitude measurements** peak-to-peak amplitude, root mean square (RMS)
  amplitude, and RMS amplitude multiplied by duration.

Amplitudes are measured on the filtered EEG before artifact masking.

See the :ref:`artifact characteristics report dictionary
<artifact_characteristics_info>` for column definitions.

When exporting both reports, look in the ``artifacts_characteristics``
folder beside the cohort report. Otherwise, look beside the recording.
Running the tool again replaces the detailed file at the same location.
If no individual artifacts remain, the file contains only the header.
Each report has a companion ``_info.tsv`` file defining its columns.

In the example, ``E:/NSRR/artifacts_characteristics/learn-nsrr01_artifacts.tsv`` has 52 rows and ``learn-nsrr02_artifacts.tsv`` 51 rows.

.. code-block:: text

   filename      group                name                 channel  start_sec  duration_sec  stage  cycle  amp_pkpk_uV  amp_rms_uV  rms_dur_uVsec
   learn-nsrr01  art_snooz_set1_NREM  art_snooz_set1_NREM  EEG      2316.0     9.0           1             62.81        8.71        78.38

Troubleshooting
---------------

**A message says that the high frequency cutoff is higher than the Nyquist frequency**

The "High cutoff" of "Filter EEG signals" is above half the sampling rate of a selected channel (100 Hz by default, for channels at 125 Hz in the example). The tool has lowered the value. Click "Run" again.

**A message says that the alias 'EEG' (or 'EMG') from the Input File Step is empty**

Fill the alias in "Input Files". Write ``NA`` in the EMG alias when there is no EMG channel.

**Artifact events of an earlier run are gone**

New artifact annotations replace existing annotations with the same group and name in each processed recording, on all channels, including those not selected. Use a different group or name to keep separate results (see the warning of `Running detection again`_).

**A channel has a single long art_snooz_channel event**

The channel was excluded by the automatic channel exclusion. See its row in the cohort report and `Running detection again`_ to reassess it.

**Too many or too few artifacts**

Choose the set of thresholds for the stages analyzed ("Stage Selection"), then adjust the thresholds of each detector. The notes of each detector in `Settings and algorithm details`_ say which threshold to change first.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

Filter EEG signals
~~~~~~~~~~~~~~~~~~

The filter is a Butterworth design implemented in second-order-section (SOS) form and applied using bidirectional zero-phase filtering. 
This approach preserves the requested magnitude response while eliminating phase distortion.

**Bandpass filter parameters**

- Type : IIR bandpass (a lowpass filter when "Low cutoff" is 0 Hz, the default)
- Family : Butterworth
- Order : 3 (internally halved and rounded down before the forward/backward pass)
- Form : second-order sections (SOS)
- Application : bidirectional zero-phase filtering (filtfilt)

**Notch filter parameters**

- Type : IIR stopband (59 to 61 Hz, or 49 to 51 Hz)
- Family : Butterworth
- Order : 20 (internally halved before the forward/backward pass)
- Form : second-order sections (SOS)
- Application : bidirectional zero-phase filtering (filtfilt)

With a notch filter, the power line contamination detector is turned off. A "Low cutoff" other than 0.3 Hz changes the power below 0.4 Hz, used by the baseline variation detector, and the tool says so.

Default thresholds
~~~~~~~~~~~~~~~~~~

The defaults below refer to **Set 1**. "Stage Selection" gives both sets.

.. csv-table:: Default thresholds by detector
   :header: "Detector", "Set 1", "Set 2"
   :widths: 32 34 34
   :class: left-align-caption wrap-table

   Flatline, 0.25 µV², 0.25 µV²
   High frequency burst, A: 4 SD; B: 8 MED; C: 0.1, A: 3 SD; B: 6 MED; C: 0.1
   Persistent noise, A: 4 SD; B: 0.1, A: 2 SD; B: 0.1
   Power line contamination, A: 0 SD; B: 0.1, A: 0 SD; B: 0.1
   Baseline variation, 4 SD, 2.5 SD
   Muscle artifact, A: 8 MED; B: 5 MED; C: 5 MED, A: 4 MED; B: 3 MED; C: 3 MED

**SD** values are multiples of the standard deviation added to the mean
of the main Gaussian component of log power. **MED** values are multiples
of the local baseline median power. The other unitless values are power ratios.

Flatline Detector
~~~~~~~~~~~~~~~~~~~~~~~

The Flatline detector identifies segments of EEG data with abnormally low amplitude signals, indicating periods where the electrode has lost contact, the amplifier has malfunctioned, or the signal pathway is interrupted. These segments appear as nearly flat traces in the raw signal and typically contain minimal power across the standard EEG frequency range.

**Detection Methodology**

The detector uses spectral power estimates computed with Welch's method to identify flatlined segments. The algorithm operates as follows:

1. The EEG signal is divided into overlapping time windows
2. Spectral power is computed for each window using Welch's method
3. The broadband power across the 1-64 Hz frequency range is estimated by integrating the power spectrum
4. Segments where the broadband power falls below a user-defined threshold are flagged as flatlines

**Fixed Parameters**

- **Frequency band**: 1-64 Hz
- **Window length / step**: 6 s / 3 s

**User-defined Parameters**

- **Group**: Output annotation group
- **Name**: Output annotation name
- **Power threshold**: Flatline detection threshold (µV²; default = 0.25)


High Frequency Burst Detector
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The High Frequency Burst detector identifies segments of EEG data containing bursts of high-frequency power (>25 Hz). These artifacts are characterized by sudden increases in spectral power within the high-frequency band and typically reflect electrode artifacts, glitches, or noise bursts that may be caused by poor electrode contact or external electromagnetic interference.

**Detection Methodology**

The detector uses spectral power estimates computed with Welch's method to identify high-frequency burst segments. The algorithm operates as follows:

1. The EEG signal is divided into overlapping time windows
2. Spectral power is computed for each window using Welch's method
3. The power in the high-frequency band (>25 Hz) is estimated by integrating the power spectrum
4. An epoch is flagged as a high-frequency burst when all three complementary thresholds are exceeded:

    - **Criterion A (Fixed threshold)**: The log10-transformed power exceeds a fixed threshold defined as the mean of the main Gaussian component plus a user-defined multiple of its standard deviation (SD). The power distribution is modeled using a three-component Gaussian Mixture Model (GMM) to account for the right-skewed distribution often caused by artifacts. This distribution is estimated from all selected derivations for the recording; therefore, excluding a derivation with poor signal quality can change the threshold applied to the remaining derivations.
    
    - **Criterion B (Adaptive threshold)**: The power exceeds a user-defined multiple of the baseline median power computed from a 30-second window surrounding the segment under evaluation.
    
    - **Criterion C (Power ratio threshold)**: The ratio of high-frequency power (25-64 Hz) to broadband power (8-64 Hz) exceeds a user-defined threshold. This criterion helps distinguish true high-frequency bursts from cases where high-frequency activity is masked by strong low-frequency components.

**Fixed Parameters**

- **Frequency band**: >25 Hz (high-frequency band)
- **Window length / step**: 0.5 s / 0.25 s

**User-defined Parameters**

- **Group**: Output annotation group
- **Name**: Output annotation name
- **Threshold Criteria**:
  
  - (A) Fixed threshold: mean + X · SD (optimal range: 3-5, default = 4), computed from all selected derivations
  - (B) Adaptive threshold: X · baseline median (optimal range: 6-10, default = 8)
  - (C) Power ratio: (25-64 Hz power) / (8-64 Hz power) (optimal range: 0.05-0.4, default = 0.1)

.. note::
    To enhance detection quality and reduce false positives, particularly during spindles, alpha activity, or beta bursts, it is recommended to first increase the power ratio threshold (C). This requires a greater proportion of signal power in the 25-64 Hz frequency band before a segment is classified as an artifact, helping to distinguish true high-frequency bursts from low-frequency-dominated signals with incidental high-frequency components.


Persistent Noise Detector
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The Persistent Noise detector identifies segments of EEG data with outlier high-frequency power (>25 Hz). These artifacts represent periods with sustained or recurring high-frequency noise and typically reflect continuous electromagnetic interference, instrumental noise, or ongoing electrode contact issues that differ from transient bursts.

**Detection Methodology**

The detector uses spectral power estimates computed with Welch's method to identify segments with outlier high-frequency power. The algorithm operates as follows:

1. The EEG signal is divided into overlapping time windows
2. Spectral power is computed for each window using Welch's method
3. The power in the high-frequency band (>25 Hz) is estimated by integrating the power spectrum
4. An epoch is flagged as persistent noise when both complementary thresholds are exceeded:

    - **Criterion A (Fixed threshold)**: The log10-transformed power exceeds a fixed threshold defined as the mean of the main Gaussian component plus a user-defined multiple of its standard deviation (SD). The power distribution is modeled using a three-component Gaussian Mixture Model (GMM) to account for the right-skewed distribution often caused by artifacts. This distribution is estimated from all selected derivations for the recording; therefore, excluding a derivation with poor signal quality can change the threshold applied to the remaining derivations.
    
    - **Criterion B (Power ratio threshold)**: The ratio of high-frequency power (25-64 Hz) to broadband power (1-64 Hz) exceeds a user-defined threshold. This criterion helps distinguish true persistent noise from cases where high-frequency activity is masked by strong low-frequency components.

**Fixed Parameters**

- **Frequency band**: >25 Hz (high-frequency band)
- **Window length / step**: 6 s / 3 s

**User-defined Parameters**

- **Group**: Output annotation group
- **Name**: Output annotation name
- **Threshold Criteria**:
  
  - (A) Fixed threshold: mean + X · SD (optimal range: 3-5, default = 4), computed from all selected derivations
  - (B) Power ratio: (25-64 Hz power) / (1-64 Hz power) (optimal range: 0.1-0.4, default: 0.1)

.. note::
    To reduce false positives, particularly during low-amplitude REM sleep, it is recommended to first increase the power ratio threshold (B). This requires a greater proportion of signal power in the 25-64 Hz frequency band before a segment is classified as an artifact, helping to distinguish true persistent noise from low-frequency-dominated signals with incidental high-frequency components.


Power Line Contamination Detector
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The Power Line Contamination detector identifies segments of EEG data corrupted by power line interference at 50 or 60 Hz. These artifacts represent electrical contamination from AC power supply and are typically characterized by narrow-band oscillations at the power line frequency, which can obscure genuine EEG activity and interfere with subsequent analysis.

**Detection Methodology**

The detector uses spectral power estimates computed with Welch's method to identify segments with power line contamination. The algorithm operates as follows:

1. The EEG signal is divided into overlapping time windows
2. Spectral power is computed for each window using Welch's method
3. The power at the power line frequency (50 or 60 Hz) is estimated by integrating the power spectrum
4. An epoch is flagged as power line contamination when both complementary thresholds are exceeded:

    - **Criterion A (Fixed threshold)**: The log10-transformed power at the power line frequency exceeds a fixed threshold defined as the mean of the main Gaussian component plus a user-defined multiple of its standard deviation (SD). The power distribution is modeled using a three-component Gaussian Mixture Model (GMM) to account for the right-skewed distribution often caused by artifacts. This distribution is estimated from all selected derivations for the recording; therefore, excluding a derivation with poor signal quality can change the threshold applied to the remaining derivations.
    
    - **Criterion B (Power ratio threshold)**: The ratio of power line frequency power (50/60 Hz) to broadband power (1-51/1-61 Hz) exceeds a user-defined threshold. This criterion helps distinguish true power line contamination from cases where power line activity is masked by strong low-frequency components.


**Fixed Parameters**

- **Frequency band**: 50 or 60 Hz (power line frequency, selectable in "Detectors Settings")
- **Window length / step**: 6 s / 3 s

**User-defined Parameters**

- **Group**: Output annotation group
- **Name**: Output annotation name
- **Threshold Criteria**:
  
  - (A) Fixed threshold: mean + X · SD (optimal range: 0-2, default: 0, where 0 is the mean), computed from all selected derivations
  - (B) Power ratio: (50/60 Hz power) / (1-61/1-51 Hz power) (optimal range: 0.05-0.2, default: 0.1)

.. note::
    To reduce false positives, particularly during low-amplitude REM sleep, it is recommended to first increase the power ratio threshold (B). This requires a greater proportion of signal power at the power line frequency before a segment is classified as an artifact, helping to distinguish true power line contamination from low-frequency-dominated signals with incidental power line components.


Baseline Variation Detector
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The Baseline Variation detector identifies segments of EEG data with elevated power in the low-frequency band (below 0.4 Hz). These artifacts are caused by slow baseline shifts in the signal, typically resulting from physiological variations such as breathing, sweat artifact, or body movement. Baseline variations can obscure genuine EEG activity and interfere with spectral analysis.

**Detection Methodology**

The detector uses spectral power estimates computed with Welch's method to identify segments with outlier low-frequency power. The algorithm operates as follows:

1. Prior to spectral analysis, the EEG signal is low-pass filtered at 0.4 Hz using a 10th-order Butterworth IIR filter in second-order sections (SOS) format, applied with zero-phase filtering (filtfilt)
2. The filtered signal is divided into overlapping time windows
3. Spectral power is computed for each window using Welch's method
4. The power below 0.4 Hz is estimated by integrating the power spectrum
5. An epoch is flagged as baseline variation when the threshold is exceeded:

    - **Fixed threshold**: The log10-transformed power exceeds a fixed threshold defined as the mean of the main Gaussian component plus a user-defined multiple of its standard deviation (SD). The power distribution is modeled using a three-component Gaussian Mixture Model (GMM) to account for the right-skewed distribution often caused by artifacts. This distribution is estimated from all selected derivations for the recording; therefore, excluding a derivation with poor signal quality can change the threshold applied to the remaining derivations.

**Fixed Parameters**

- **Frequency band**: Below 0.4 Hz (low-frequency band)
- **Window length / step**: 8 s / 4 s
- **Pre-detection filter**: 10th-order Butterworth low-pass at 0.4 Hz (SOS format, bidirectional zero-phase filtering)

**User-defined Parameters**

- **Group**: Output annotation group
- **Name**: Output annotation name
- **Threshold Criteria**:
  
    - Fixed threshold: mean + X · SD (optimal range: 3.5-5, default: 4), computed from all selected derivations

.. warning::
    The bandpass filter in "Filter EEG signals" may affect power estimates below 0.4 Hz. Verify that your settings preserve the low-frequency components relevant to baseline variation detection.

.. note::
    To reduce false positives, particularly during sleep stages with large delta waves, increase the threshold value to require higher deviations from the baseline mean. A value of 5 helps reduce false positives in recordings with prominent low-frequency activity.


Muscle Artifact Detector
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The Muscle Artifact detector identifies segments of EEG data containing bursts of myogenic activity (muscle-related electrical activity). These artifacts are characterized by high-frequency oscillations in the 20.25-32.0 Hz frequency band, which typically reflect involuntary muscle contractions or tremors. The detector can utilize both EEG and EMG (electromyography) signals to enhance detection accuracy by identifying periods where muscle activity is elevated.

**Detection Methodology**

The detector uses spectral power estimates computed with Welch's method to identify muscle artifact segments. The algorithm operates as follows:

1. The EEG signal (0.3-30 Hz filtered and down sampled to 64 Hz) is divided into overlapping time windows
2. Spectral power is computed for each window using Welch's method
3. The power in the myogenic frequency band (20.25-32.0 Hz) is estimated by integrating the power spectrum
4. A 3-minute local baseline window is used to establish the baseline activity level for comparison
5. A window is flagged if criterion A is met, or if both B and C are met simultaneously. Without EMG, only A applies.

   - **Criterion A (EEG only)**: EEG power exceeds A times the local EEG baseline median.
   
   - **Criterion B (EMG)**: EMG power exceeds B times the local EMG baseline median.
   
   - **Criterion C (EEG with EMG)**: EEG power exceeds C times the local EEG baseline median.

**Fixed Parameters**

- **Frequency band**: 20.25-32.0 Hz (myogenic activity range)
- **Window length / step**: 4 s / 2 s
- **Baseline window**: 3 minutes
- **EEG preprocessing**: Bandpass filter (0.3-30 Hz, 6th order Butterworth IIR filter SOS format, bidirectional zero-phase filtering), downsampling (64 Hz)

**User-defined Parameters**

- **Group**: Output annotation group
- **Name, EEG only**: Event name for artifacts detected exclusively from the EEG signal (high-threshold criterion)
- **Name, with the EMG**: Event name for artifacts detected using both EEG and EMG signals (combined criteria)
- **Threshold Criteria**:
  
  - (A) High threshold on the EEG: X · baseline median (optimal range: 5-9, default: 8)
  - (B) Threshold on the EMG: X · baseline median (optimal range: 4-6, default: 5)
  - (C) Low threshold on the EEG: X · baseline median (optimal range: 4-6, default: 5)

.. note::
    To enhance detection quality and reduce false positives, it is recommended to adjust the threshold values based on the characteristics of your data. Start by increasing the "(A) High threshold on the EEG" threshold if spindles and alpha waves are being incorrectly flagged as artifacts. Similarly, adjust the "(B) Threshold on the EMG" and "(C) Low threshold on the EEG" thresholds if the signal quality varies significantly across your dataset.


Automatic channel exclusion
~~~~~~~~~~~~~~~~~~~~~~~~~~~

In "Output Files", select "Automatically exclude highly corrupted channels".
This option applies to the entire channel, even when only one stage in one
cycle triggers the decision.

1. Set "Artifact threshold" (default 10%).
2. Choose "Sleep stages" for the decision (default N2 and N2N3). These do not
   extend the detection periods chosen in "Stage Selection". Select N2 and
   N3 separately to test each stage, or "N2N3" to test their combined time.
   "NREM" combines N1, N2 and N3.
3. Enter "Sleep cycles" as comma-separated numbers (default ``1, 2``),
   up to the limit in "Hours and Cycles". Leave this field blank to test
   only the total for each selected stage.

For each channel, stage and period, Snooz calculates

**Artifact percentage = 100 × time covered by artifacts / analyzed time**

Only time within the detection periods and available signal counts, after
removing the intervals selected in "Non valid events". Overlapping artifacts
count once. A period with no analyzed time has no percentage, not 0%.

Snooz always tests the stage total across the analyzed recording. It also
tests each selected cycle separately. If **any** of these percentages
**reaches or exceeds** the threshold, Snooz marks the channel for exclusion.

.. csv-table:: Example: 10% threshold, N2, cycles 1 and 2
   :header: "Channel", "All N2", "N2 in cycle 1", "N2 in cycle 2", "Excluded"

   C3, 2%, 3%, 1%, No
   C4, 5%, 12%, 3%, Yes
   T6, 23%, 35%, 15%, Yes

C4 exceeds the threshold in cycle 1 even though its overall N2 percentage
is only 5%. With the cycle field blank, only T6 would be excluded.

Excluded epochs and channels do not contribute to the analyzed duration or the
artifact percentage.

Running detection again
~~~~~~~~~~~~~~~~~~~~~~~

In the cohort report, ``channel_previously_excluded`` tells you whether
the channel already had an ``art_snooz_channel`` marker before the run.
``channel_excluded`` reports only the current automatic decision. It is blank
when automatic exclusion is off or no selected period can be evaluated.

**Objective: Analyze channels with no previous exclusion.**

  * **Action** Run detection with automatic channel exclusion enabled and no
    invalid events selected.
  * **Expected result** ``channel_previously_excluded`` is ``False``. If the
    artifact percentage is below the configured threshold in the selected
    stages and periods, the channel is retained and ``channel_excluded`` is
    ``False``. If the percentage reaches or exceeds the threshold in any
    selected stage or period, ``channel_excluded`` is ``True`` and Snooz
    creates an ``art_snooz_channel`` annotation. If no selected period can be
    evaluated, ``channel_excluded`` is blank and no exclusion is added.

**Objective: Keep previously excluded channels excluded.**

  * **Action** Select ``art_snooz_channel`` in "Non valid events".
  * **Expected result** Channels with this full-channel annotation remain
    excluded from analysis. Since no selected period can be evaluated, 
    ``channel_excluded`` is blank and Snooz keeps the existing annotation.

**Objective: Reassess previously excluded channels.**

  * **Action** Leave ``art_snooz_channel`` unselected in "Non valid events"
    so channels marked with it are included in the new analysis.
  * **Expected result** ``channel_previously_excluded`` is ``True``, while
    ``channel_excluded`` reflects the new measurements. If the artifact
    percentage reaches or exceeds the threshold in any selected stage or
    period, Snooz keeps the existing annotation. If it is below the threshold
    in all selected stages and periods, Snooz removes the annotation and saves
    individual detections. If no decision is possible, ``channel_excluded`` is
    blank and Snooz keeps the existing annotation.


If automatic channel exclusion is disabled, Snooz keeps previous
``art_snooz_channel`` annotations. To remove annotations manually, use :doc:`Edit Snooz Annotations
<Annotations_Editor>`.

The decision uses only the analyzed stages and periods, which may differ from
the earlier run.

.. warning::

   Writing new artifact annotations can replace existing events with the
   same group and name across channels, including channels not selected
   for this run. Use a different group or name to keep separate results.

Hours and Cycles
~~~~~~~~~~~~~~~~

"Maximum number of sleep cycles" (default 6) and "Maximum number of hours" (default 9) of the cohort report, under "Output Files" in the steps column. Time beyond the reporting limits
still contributes to the totals.

Sleep Cycles
~~~~~~~~~~~~

The sleep cycles of the cohort report and of the automatic channel exclusion are defined in "Sleep Cycles", under the introduction in the steps column (see :ref:`Sleep_Cycles_definition`). Review these settings if you use cycle-based results.

The modules
~~~~~~~~~~~

The process of the tool reads the recordings with :ref:`module_psgreader` and their EEG and EMG channels with :ref:`module_aliassignals`, filters them with :ref:`module_filtersignal` and selects the stages with :ref:`module_sleepstageevents` and the non valid events with :ref:`module_filterevents`, whose signal is reset by :ref:`module_resetsignalartefact`. :ref:`module_resample` downsamples the signals of the muscle detector. Each detector is made of :ref:`module_stft` and :ref:`module_spectraldetector` modules, whose events are put together by :ref:`module_eventcombine`. :ref:`module_artifactdetails` writes the reports and decides the channel exclusion, :ref:`module_sleepcyclesdelimiter` delimits the sleep cycles, and :ref:`module_psgwriter` writes the events in the annotation files.

References
----------

[1] Brunner, D. P., Vasko, R. C., Detka, C. S., Monahan, J. P., Reynolds, C. F., III, & Kupfer, D. J. (1996). Muscle artifacts in the sleep EEG: Automated detection and effect on all-night EEG power spectra. *Journal of Sleep Research, 5*\ (3), 155–164. https://doi.org/10.1046/j.1365-2869.1996.00009.x

Version history
---------------

* Unreleased

* v2.1.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.6.0 — Distributed with CEAMS package version 7.3.0 / Snooz beta 3.0.0
    - Handle bad channels properly, including those identified in “Inspect EEG Channels.”
    - Provide two sets of default threshold values, depending on the selected sleep stages.
    - Verify alias definitions from step “1 - Input Files” before running the tool.

* v2.7.0 : Distributed with CEAMS package version 7.4.0 — Snooz 1.0.0
    - Add error handling workflow for PSG loading from workspaces and display failed files in the UI.
    - Add error handling workflow for duplicated sleep stages.
    - Supports a list of EMG channels for the muscle artifact detector.

* v2.8.2 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Support artifact detection when no EMG channel is available.
    - Updated the UI to clarify that spectral power estimation is based on the Welch method rather than STFT.
    - Fixed option labels that were cut in the Detectors Settings step.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v2.9.1 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool. The pictures of real EEG are replaced by illustrations of simulated artifacts, drawn by the tool.
    - Corrected the tooltips of the flatline threshold (in µV²), of the muscle artifact thresholds (in times the baseline median) and of the group and name of the artifact events common to all the detectors.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - “Select all” and “Reset all files” in the “Non valid events” step are faster with many files. With no file selected, the search and “Select all” act on the events of all the files, and the search ignores the case.
    - The “Input Files” step checks the annotations of each file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error, instead of the question about missing annotation files and the table of sleep stage warnings. See :ref:`annotation_check`.
    - Added optional cohort and per-recording artifact characteristics reports.
    - Added automatic channel exclusion and separate indicators for existing markers and current decisions.
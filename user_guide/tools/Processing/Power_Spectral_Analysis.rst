.. _Power_Spectral_Analysis:

===============================
Analyze EEG Spectral Power
===============================

What it does and what you get
-----------------------------

The tool assess the intensity (or power) of a time-domain signal across various frequency bands.

The analysis can be performed on chosen annotations (see :ref:`PSA_per_event_info_csv` for the variable definition) or can be carried out for each sleep stage (see :ref:`PSA_per_stage_info_csv` for the variable definition).

The tool gives

* a report (.tsv file) for the cohort, one line per subject, channel and frequency band, with the spectral power of each sleep stage or of the chosen annotations, in total, per hour and per sleep cycle (see `Results`_);
* with a periodic/aperiodic method, two reports, one for the periodic power and one for the aperiodic power.

The PSG files and their annotation files are not modified.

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

**Sleep stages**

.. note::

    For the report per sleep stages, you must specify the stages to be incorporated into the analysis, but there is also the possibility to run the tool on "unscored" data.

The "Input Files" step checks the annotation file of each file (see :ref:`annotation_check`).

**Channels**

One or more EEG channels per recording. Each selected channel is analyzed on its own. The "High cutoff" of the band-pass filter and the "Last frequency analyzed" must be at most half the sampling rate of the channels.

**Artifacts**

.. warning::

    The artifacts must be previously detected and saved in the annotation file in order to remove the artifacts from the analysis.

They can be detected with :ref:`Artifact_Detection`, then selected in "Events to exclude".

.. _Power_Spectral_Analysis_run:

Run it step by step
-------------------

The example analyzes the spectral power of the channels ``EEG`` and ``EEG(sec)`` of the two NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, saved with their Snooz .tsv annotation files in ``E:/NSRR`` (see :ref:`first_analysis`), per sleep stage. It keeps the defaults of the tool, except the "High cutoff" of the band-pass filter, set to 35 Hz because the EEG channels of these recordings are sampled at 125 Hz.

**1. "Input Files"**

Start by opening your PSG files (.edf, .sts or .eeg). Click "Add files" or "Add folders". Each file gets the mark of the check of its annotation file, and "Annotation check" under the list sums it up (see :ref:`annotation_check`).

Select a file in "PSG files" to see its montages and its channels, check that its montage is ticked in "Montages", and tick its EEG channels in "Channels". Do it for each file. In the example, tick ``EEG`` and ``EEG(sec)``.

.. image:: ./Power_Spectral_Analysis/psa_input_files.png
   :width: 600
   :alt: The step Input Files with the two NSRR recordings and the channels EEG and EEG(sec) ticked
   :align: center

**2. "Events to exclude"**

Select events to exclude from the analysis (i.e. artefacts previously detected and saved in the annotation file). The FFT windows that overlap a selected event are not valid and are left out of the averages. "Reset the signal of excluded events" sets the signal to zero during the excluded events, with smoothed edges, only for specific artefacts, such as tACS.

In the example, nothing is selected.

**3. "Filter Settings"**

The user must define the bandwidth of the bandpass filter and can optionally add a power-line notch filter.

Filters are applied to the signals prior to running the tool. The original signals stored in the PSG files remain unchanged.

#. "Bandpass filter" is checked by default, with the "Low cutoff" (default 0.3 Hz) and the "High cutoff" (default 100 Hz). The "High cutoff" must be lower than half the sampling rate of the channels.
#. To add the notch filter, check "Power line notch filter" and choose "60 Hz" or "50 Hz".

In the example, set the "High cutoff" to 35 Hz.

.. image:: ./Power_Spectral_Analysis/psa_filter.png
   :width: 600
   :alt: The step Filter Settings with the band-pass filter from 0.3 to 35 Hz and no notch filter
   :align: center

**4. "Section Selection"**

Specify the segment of the signal on which you intend to perform the analysis

* on chosen annotations ("Specific annotations (chosen in the next step)");
* for each sleep stage selected by the user ("Sleep stages and/or cycles"), with the stages to include in "Sleep stages" ("Wake", "N1", "N2", "N3", "R" and "NREM" by default, "Unscored" for the epochs without a sleep stage).

Additionally, in "Sleep periods", you have the following options

#. Run the analysis exclusively on the signal within the sleep cycles ("Analyse power in sleep cycles only").
#. Run the analysis on the signal within the sleep cycles while excluding NREM periods ("Exclude NREM periods").
#. Run the analysis on the signal within the sleep cycles while excluding REM periods ("Exclude REM periods").

"Exclude NREM periods" is not available when a NREM stage is selected, and "Exclude REM periods" when "R" is selected. With chosen annotations, all the stages are used and the options are not available.

In the example, keep the defaults.

.. image:: ./Power_Spectral_Analysis/psa_section.png
   :width: 600
   :alt: The step Section Selection with the analysis per sleep stage, the stages Wake, N1, N2, N3, R and NREM checked and no sleep period option
   :align: center

**5. "Annotations Selection"**

If the analysis is performed on chosen annotations, select them. Check "Analyze events only on their annotated channel" to analyze each event on its own channel only. Leave it unchecked to analyze the channels of "Input Files" at the time of the events, for example the spectral power of an EEG channel during REM events scored on an EOG channel.

In the example, the analysis is per sleep stage and the step is not available.

**6. "Spectral Settings"**

The analysis is performed by dividing the signal into multiple short windows to estimate spectral power. This procedure is based on Welch’s [1] method, which applies a Fast Fourier Transform (FFT) to each window and averages the resulting periodograms. Define the window length (s) used for each FFT and the step size (s) between consecutive windows ("Window length" and "Window step" in "FFT windows", 5 s by default).

It is common to average the power from a few frequency bins in order to estimate the spectral power in a frequency band. Define the width (Hz) of the frequency bands you are interested in ("Width of each mini band", 1 Hz by default). Define also the first and last frequency to analyze ("First frequency analyzed", 0 Hz by default, and "Last frequency analyzed", 30 Hz by default; the maximum is half the sampling frequency (Hz) of the channels to analyze).

In "Power spectral analysis", choose the method, "Standard Spectrum (Welch)" (default), "Periodic/Aperiodic Decomposition (IRASA)" or "Periodic/Aperiodic Decomposition (FOOOF)" (see `Settings and algorithm details`_). With chosen annotations, only the standard spectrum is available.

In the example, keep the defaults.

.. image:: ./Power_Spectral_Analysis/psa_spectral.png
   :width: 600
   :alt: The step Spectral Settings with 5 s FFT windows, 1 Hz mini bands from 0 to 30 Hz and the standard spectrum (Welch)
   :align: center

**7. "Output Files"**

Whether the analysis is performed per sleep stage or per chosen annotations, define how to average the spectral power across the recording, in "Spectral power distribution to export".

- "Total" generates the average through the whole recording (always exported).
- Choose "Distribution per hour" to generate the average for each elapsed clock hour and for each stage hour, from hour 1.
- Choose "Distribution per sleep cycle" to generate the average per sleep cycle, from sleep cycle 1.

The maximum number of hours or sleep cycles are defined in the configuration page "Hours and Cycles" (see `Settings and algorithm details`_).

Then click "Choose" in "Output file" and choose the .tsv file of the report, and click "Run".

.. warning::
    The output data is added (appended) to the output file, the output file will be modified each time the tool is run.

In the example, keep the three distributions and choose ``E:/NSRR/psa_cohort.tsv``.

.. image:: ./Power_Spectral_Analysis/psa_output.png
   :width: 600
   :alt: The step Output Files with the three distributions checked and the output file E:/NSRR/psa_cohort.tsv
   :align: center

Results
-------

In the example, the run took a few seconds and wrote ``E:/NSRR/psa_cohort.tsv``, with 120 lines (2 recordings, 2 channels and 30 mini bands of 1 Hz, from 0 to 30 Hz), and its information file ``psa_cohort_info.tsv``.

**The report**

The output file is a .tsv (tab separated values) file. Each line is specific to a subject, a channel and a frequency band. The first columns describe the recording, the sleep cycle definition, the excluded artefacts, the channel and the FFT windows; the next columns give, for each section analyzed, the number of FFT windows, the number of valid FFT windows and the spectral power, per sleep stage

* in total (``total_``);
* per elapsed clock hour (``clock_h1_`` to ``clock_h9_``) and per hour spent in each sleep stage (``stage_h1_`` to ``stage_h9_``), with "Distribution per hour";
* per sleep cycle (``cyc1_`` to ``cyc6_``, with the length of each cycle), with "Distribution per sleep cycle".

The starting point is either the first sleep stage or the sleep onset, depending on the settings in "Section Selection" ("Analyse power in sleep cycles only").

The file ``<name>_info.tsv``, written next to the report, describes each column. See :ref:`PSA_per_stage_info_csv` and :ref:`PSA_per_event_info_csv` for the variable definition. In the example, the first mini bands of the channel ``EEG`` are as below. ``total_N2_fft_win_valid_count`` is the number of valid fft windows in N2, and ``total_N2_act``, ``total_N3_act`` and ``total_R_act`` the total spectral power (uV^2) in N2, N3 and rem, as in the information file of the report.

.. list-table::
   :widths: 20 15 12 12 18 15 15 15
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - filename
     - channel_label
     - freq_low_Hz
     - freq_high_Hz
     - total_N2_fft_win_valid_count
     - total_N2_act
     - total_N3_act
     - total_R_act
   * - learn-nsrr01
     - EEG
     - 0
     - 1
     - 3138
     - 37.32
     - 80.26
     - 13.96
   * - learn-nsrr01
     - EEG
     - 1
     - 2
     - 3138
     - 41.30
     - 67.39
     - 11.35
   * - learn-nsrr02
     - EEG
     - 0
     - 1
     - 2394
     - 62.75
     - 191.91
     - 78.66
   * - learn-nsrr02
     - EEG
     - 1
     - 2
     - 2394
     - 73.69
     - 180.98
     - 37.68

**Periodic/aperiodic report**

If the user selects the periodic/aperiodic power spectral analysis, two separate .tsv report files will be generated, one for the periodic power spectral analysis and one for the aperiodic power spectral analysis (``<name>_periodic.tsv`` and ``<name>_aperiodic.tsv``, each with its information file).

**FOOOF report**

The FOOOF periodic and aperiodic reports include columns ending in ``_fit_err`` and ``_fit_r2``. The prefix identifies the analyzed period and, when applicable, the sleep stage. For example, ``clock_h7_W_fit_err`` describes the fit for wakefulness during elapsed clock hour 7.

These indicators describe the **full fitted model** (periodic and aperiodic
components combined) over the analyzed frequency range. They do not measure
the accuracy of an individual peak or of either component separately. The same
scores are reported in both component reports and repeated across frequency
band rows for a given subject, channel and analyzed period.

``_fit_err``
    Mean absolute difference between the input log10 power spectrum and the
    full fitted model. Lower values indicate a closer fit. The error is
    expressed in log10 power space, not as a percentage or in linear power
    units. It is missing when no fit was performed or no finite error is
    available.

``_fit_r2``
    Squared Pearson correlation between the input log10 power spectrum and
    the full fitted model. Values closer to 1 indicate stronger agreement in
    spectral shape, but do not guarantee accurate peak parameters or component
    separation. It is missing when no fit was performed or the metric is
    undefined.

No quality rejection threshold is applied. These indicators are provided for
inspection, and a low R2 or high error alone does not exclude the result from
the report. Missing indicators must not be interpreted as zero error or a
successful fit.

**Report information**

.. toctree::
   Power_Spectral_Analysis/PSA_per_stage_info_csv
   Power_Spectral_Analysis/PSA_per_event_info_csv

Troubleshooting
---------------

**A file has a red or amber mark in "Input Files"**

The check of its annotation file found a problem to fix (red) or a note (amber). Point at the file to read what was found and what to do (see :ref:`annotation_check`).

**"Run" says the high frequency cutoff is higher than the Nyquist frequency**

The "High cutoff" of "Filter Settings" (100 Hz by default) must be lower than half the sampling rate of the selected channels. Lower it, for example to 35 Hz for channels sampled at 125 Hz.

**"Run" says the width of each mini band is not a multiple of the frequency bins**

The "Width of each mini band" must be a multiple of 1 / "Window length" (0.2 Hz with 5 s windows, 0.25 Hz with 4 s windows). Change one of them in "Spectral Settings".

**"Run" says the first frequency cannot be 0 Hz**

IRASA does not support the zero frequency. Set "First frequency analyzed" above 0 Hz.

**The report has more lines than expected**

The data are appended to the output file at each run. Choose a new file in "Output Files" for a new analysis.

**The columns of an hour or a cycle are empty**

The hour or the cycle has no data in the recording, or the distribution was not checked in "Output Files".

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Filter Settings**

The filter is a Butterworth design implemented in second-order-section (SOS) form and applied using bidirectional zero-phase filtering.
This approach preserves the requested magnitude response while eliminating phase distortion.

**Bandpass filter parameters:**

- Type : IIR bandpass
- Family : Butterworth
- Order : 6 (internally halved before the forward/backward pass)
- Form : second-order sections (SOS)
- Application : bidirectional zero-phase filtering (filtfilt)

**Notch filter parameters:**

- Type : IIR stopband
- Family : Butterworth
- Order : 20 (internally halved before the forward/backward pass)
- Form : second-order sections (SOS)
- Application : bidirectional zero-phase filtering (filtfilt)

**Spectral Settings**

.. note::

    The frequency bin resolution (Hz) depends of the window length (s) used to perform each FFT.

    Frequency bin resolution : 1 / [fft windows length (s)]

    I.e. 1 / 5 s = 0.2 Hz or 1 / 4 s = 0.25 Hz

The width of the mini bands must be a multiple of the frequency bin resolution. The first band can be smaller.

**Power spectral analysis methods:**

- **Standard power spectral analysis**

  The power is estimated with the Welch's method for each frequency bin and then averaged across the frequency bins of a frequency band.

- **Periodic/Aperiodic with IRASA method**

  The periodic/aperiodic power is estimated with the Irregular Resampling Auto-Spectral Analysis (IRASA) method for each frequency bin and then averaged across the frequency bins of a frequency band [2].

  The IRASA method is based on the principle that periodic and aperiodic components of the power spectrum can be separated by resampling the signal at non-integer rates. This method is applied on each selected window of the signal, leading to be more time consuming than the FOOOF method which is applied on the averaged power across the frequency bins of a frequency band.

  IRASA, implemented with yasa library, methods, were implemented with the default parameters of the original publications [2].

- **Periodic/Aperiodic with FOOOF method**

  The periodic/aperiodic power is estimated with the Fitting Oscillations & One-Over-F (FOOOF) method for the averaged power across the frequency bins of a frequency band [3].

  The FOOOF method is based on the principle that the power spectrum can be decomposed into aperiodic (aperiodic) and periodic (periodic) components by fitting a model to the power spectrum.

  FOOOF, implemented with fooof library, methods, were implemented with the default parameters of the original publications [3].

.. warning::

    **FOOOF numerical sensitivity and reproducibility**

    FOOOF uses peak detection and numerical optimization to separate periodic
    and aperiodic components. Small numerical differences in the input spectrum
    or fitting calculations can change the detected peaks or fitted parameters,
    particularly for weak, overlapping or near-threshold peaks.

    Results may therefore differ across operating systems, library versions or
    numerical environments, even with the same data and analysis settings.
    Differences need not be limited to the last decimal places. Some fits can
    produce noticeably different component powers while retaining similar
    full-model error and R2 scores.

    For reproducibility, record the Snooz and package versions, analysis
    settings and numerical environment. Inspect the spectrum and fitted model
    when results differ substantially; similar quality scores alone do not
    establish equivalent periodic or aperiodic results.

**The averages**

The averages include only the valid FFT windows, the clean windows of the selected stages or periods. When "Analyse power in sleep cycles only" is checked in "Section Selection", the analysis starts at the sleep onset and the gaps between the cycles are not analysed. Otherwise the whole recording is analysed, even before the sleep onset and after the last asleep epoch.

**Hours and Cycles**

"Maximum number of hours" (default 9) and "Maximum number of sleep cycles" (default 6) of the report, on the page "Hours and Cycles" under "Output Files" in the steps column. The hours and the cycles after these numbers are not reported.

**Sleep Cycles**

| **Common settings**
| Define the sleep cycles criteria for your study, in "Sleep Cycles" under "EEG Spectral Power" in the steps column.
| For more information, see :ref:`Sleep_Cycles_definition`.

**The modules**

The process of the tool reads the recordings with :ref:`module_psgreader`, filters the signals with :ref:`module_filtersignal`, delimits the sleep cycles with :ref:`module_sleepcyclesdelimiter` and selects the epochs of the chosen stages with :ref:`module_sleepstageevents`. The excluded events are set to NaN by :ref:`module_resetsignalartefact`. The spectra are computed by :ref:`module_stft` (Welch and FOOOF) or :ref:`module_irasayasa` (IRASA), and the reports are written by :ref:`module_psacompilation` (Welch and IRASA) or :ref:`module_psacompilationfooof` (FOOOF). On chosen annotations, the signals of the events are made by :ref:`module_signalsfromevents` and the report is written by :ref:`module_psaonevents`.

References
----------

[1] Welch, P. D. (1967). The use of fast Fourier transform for the estimation of power spectra: A method based on time averaging over short, modified periodograms. *IEEE Transactions on Audio and Electroacoustics*, *15*\ (2), 70–73. https://doi.org/10.1109/TAU.1967.1161901

[2] Wen, H., & Liu, Z. (2016). Separating fractal and oscillatory components in the power spectrum of neurophysiological signal. *Brain Topography*, *29*\ (1), 13–26. https://doi.org/10.1007/s10548-015-0448-0

[3] Donoghue, T., Haller, M., Peterson, E. J., Varma, P., Sebastian, P., Gao, R., Noto, T., Lara, A. H., Wallis, J. D., Knight, R. T., Shestyuk, A., & Voytek, B. (2020). Parameterizing neural power spectra into periodic and aperiodic components. *Nature Neuroscience*, *23*\ (12), 1655–1665. https://doi.org/10.1038/s41593-020-00744-x

Version history
---------------

* v2.1.0 : Distributed with CEAMS package version 7.2.0 — Snooz beta 2.0.1
    - Initial release of the tool.

* v2.7.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Refactored the output report to distinguish between elapsed clock time and sleep-stage time.
    - Added new variables representing the combined N2 + N3 stages.
    - Added support for duplicated annotation names in different annotation groups.
    - Improve path, filename, and extension handling for sleep cycle warning log file.

* v3.1.0 : Distributed with CEAMS package version 7.4.0 — Snooz 1.0.0
    - Periodic/Aperiodic power spectral analysis is now available in addition to the standard spectral analysis.
    - The output report exports two separate reports for periodic and aperiodic power spectral analysis if the user selects to analyse them.
    - Add error handling workflow for PSG loading from workspaces and display failed files in the UI.
    - Add error handling workflow for duplicated sleep stages in the annotation file.

* v4.6.2 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Fixed the widget enabling/disabling issue in Step 5: Annotation Selection.
    - Replaced occurrences of the term "rhythmic" with "periodic" throughout the UI and output reports.
    - Added support for artifact removal in per-annotation analyses.
    - Added support for analyzing EEG power spectra based on the timing of events detected in another signal (e.g., REM tonic events detected in EOG signals).
    - Added power distribution by hour and by sleep cycle to the spectral analysis per-annotation report.
    - Unified column names across the per-stage and per-event reports.
    - Ensure the multilingual PSG header reader uses UTF-8 encoding to generate valid UTF-8 reports.
    - Made spectral bin selection robust to non-integer sampling rates and support minimum bandwidths as narrow as the frequency-bin resolution.
    - Optimized the report writing.
    - Fixed minimum FFT window duration checks, particularly for non-integer sampling rates.
    - Fixed filter cutoff validation prior to running the analysis.
    - Fixed workspace loading to keep FOOOF and IRASA settings.
    - Added full-model FOOOF fitting error and squared-correlation indicators to the periodic and aperiodic reports.
    - Fixed labels that were cut in the Spectral Settings and Output Files steps.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).

* v4.6.4 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool: the settings come first, in cards, with a short help; the limits and the things to do first are in callouts, and how the methods work at the end of the pages. The introduction lists the steps and the accepted files, with the methods and references on demand.
    - Redesigned the pages shared with other tools: Sleep Cycles, Input Files, Events to exclude and Annotations Selection. The helps of the event lists are in tooltips.
    - The Montages and Channels tables of the Input Files step show the name of the file; its tooltip shows the whole path.
    - The references follow one format: APA style, with a DOI link.
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - “Select all” and “Reset all files” in the “Events to exclude” and “Annotations Selection” steps are faster with many files. With no file selected, the search and “Select all” act on the events of all the files, and the search ignores the case.
    - The “Input Files” step checks the annotations of each file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error, instead of the question about missing annotation files and the table of sleep stage warnings. See :ref:`annotation_check`.

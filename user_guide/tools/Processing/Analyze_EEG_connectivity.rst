.. _Analyze_EEG_connectivity:

======================================
Analyze EEG Functional Connectivity
======================================

What it does and what you get
-----------------------------

The **Analyze EEG Functional Connectivity** module computes both functional and directional brain connectivity using three established EEG measures:

- **wPLI (Weighted Phase Lag Index)**: estimates non-zero-lag phase synchronization, minimizing volume conduction artifacts.
- **dPLI (Directed Phase Lag Index)**: estimates the direction of phase-lead/lag between pairs of EEG channels.
- **AEC (Amplitude Envelope Correlation)**: estimates coupling between amplitude envelopes of band-limited EEG signals. Signals are orthogonalized before envelope extraction to reduce spurious connectivity from volume conduction (leakage).

For wPLI and dPLI, the tool automatically applies statistical correction using surrogate data testing and Wilcoxon signed-rank tests to retain only significant connections. AEC does not use surrogate testing; leakage correction is used instead.

The tool gives, for each recording and the measure chosen

* the connectivity matrix (.tsv) and its heatmap (.png);
* a head connectivity plot (.png), when the channels are found in a standard montage;
* the network properties and the participation coefficients (.tsv), with wPLI and at least 32 channels (see `Results`_).

The PSG files and their annotation files are not modified.

Before you start
----------------

**PSG files**

Start by opening your PSG files (.edf, .eeg or .sts).

* The Snooz .tsv annotation file is also needed for the EDF format.
* The .sig file is also needed for Stellate format.
* The whole NATUS subject folder is also needed for the .eeg format.

For more details on accepted formats, see :ref:`accepted_format`. The "Input Files" step checks the annotation file of each file (see :ref:`annotation_check`).

**Channels and epochs**

The tool requires at least two clean brain channels and two valid epochs to run.

.. important::

   Connectivity cannot be performed on

   - Fewer than 2 channels
   - Fewer than 2 valid epochs

**Preprocessing**

.. note::
   For optimal results, it is strongly recommended to preprocess your data using the **EEGInspector** app in Snooz (see :ref:`EEGInspector`). This allows you to mark and exclude

   - Non-brain channels (e.g., EOG, EMG, ECG)
   - Noisy/bad channels
   - Noisy epochs

The channels marked as non-brain or bad channels by EEGInspector are removed from the analysis.

.. _Analyze_EEG_connectivity_run:

Run it step by step
-------------------

The example computes the wPLI between the channels ``EEG`` and ``EEG(sec)`` of the two NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, saved with their Snooz .tsv annotation files in ``E:/NSRR`` (see :ref:`first_analysis`), with the defaults of the tool.

**1. "Input Files"**

Click "Add files" or "Add folders". Each file gets the mark of the check of its annotation file, and "Annotation check" under the list sums it up (see :ref:`annotation_check`).

Select a file in "PSG files" to see its montages and its channels, check that its montage is ticked in "Montages", and tick its EEG channels in "Channels". Do it for each file. In the example, tick ``EEG`` and ``EEG(sec)``.

.. image:: ./Analyze_EEG_connectivity/con_input_files.png
   :width: 600
   :alt: The step Input Files with the two NSRR recordings and the channels EEG and EEG(sec) ticked
   :align: center

**2. "Events Exclusion"**

Use previously saved artifact annotations (e.g., from EEGInspector, Snooz artifact detection tool) to exclude noisy data from connectivity calculations.

In the example, nothing is selected.

**3. "Filter Settings"**

- **Frequency Band Selection**:
  Choose a predefined band (Delta, Theta, Alpha, Beta, Full) or define a custom band to match your research question. In "Frequency band", "Full frequency band (0.16–30 Hz)" is the default; with "Custom frequency band", set the "Low cutoff" and the "High cutoff".

- **Recording Scope Selection**:
  Select Sleep Stages to analyze specific stages, Unscored to analyze the full recording or a chosen time segment, or Specific Annotations to base the analysis on event markers. In "Recording scope", "Sleep stages" is the default, with "N1", "N2", "N3" and "REM" checked. With "Unscored", check "Trim the signal" and set the "Start time" and the "Duration" (default 300 s) to analyze a segment.

In the example, keep the defaults.

.. image:: ./Analyze_EEG_connectivity/con_filter.png
   :width: 600
   :alt: The step Filter Settings with the full frequency band and the sleep stages N1, N2, N3 and REM
   :align: center

**4. "Annotation Selection"**

Select specific annotations/events to perform connectivity analysis on. You can choose multiple annotations if needed. The step is used only with "Specific annotations (chosen in the next step)" in "Filter Settings".

In the example, the analysis is on the sleep stages and nothing is selected.

**5. "Connectivity Settings"**

- **Connectivity Type**:
  Choose between wPLI, dPLI, or AEC ("Weighted phase lag index (wPLI)", the default, "Directed phase lag index (dPLI)" or "Amplitude envelope correlation (AEC)"). To use more than one measure, run the tool once for each.

- **Epoch Parameters** (all methods), in "Epochs":

  - Epoch length (seconds), "Epoch length", default 10 s
  - Epoch overlap (seconds), "Epoch overlap", default 0 s

- **Statistical testing** (wPLI and dPLI only; these controls are disabled for AEC):

  - Number of surrogates (for statistical testing), "Number of surrogates", default 20
  - P-value threshold (to retain only significant connections), "p-value", default 0.05

  Statistical testing ensures connections are not due to chance and provides more reliable connectivity estimates.

- **Network Properties Settings** (wPLI only; this section is disabled for dPLI and AEC), in "Network properties", the "Threshold of the connectivity matrix" (see `Settings and algorithm details`_).

In the example, keep the defaults.

.. image:: ./Analyze_EEG_connectivity/con_connectivity.png
   :width: 600
   :alt: The step Connectivity Settings with wPLI, 10 s epochs without overlap, 20 surrogates, the p-value 0.05 and the minimally spanning tree
   :align: center

**6. "Output Files"**

All files are saved in the selected Output folder, or next to the input file if "Save the output files in the folder of each recording" is checked (the default). To choose a folder, uncheck it and click "Choose". Then click "Run".

In the example, keep the default.

.. image:: ./Analyze_EEG_connectivity/con_output.png
   :width: 600
   :alt: The step Output Files with the output files saved in the folder of each recording
   :align: center

Results
-------

In the example, the run took about 10 seconds and wrote, next to each recording, the connectivity matrix and its heatmap, ``learn-nsrr01_wpli_convalue.tsv``, ``learn-nsrr01_wpli_conheatmap.png``, ``learn-nsrr02_wpli_convalue.tsv`` and ``learn-nsrr02_wpli_conheatmap.png``. With two channels, no head connectivity plot and no network properties are written. The wPLI between ``EEG`` and ``EEG(sec)`` is 0.088 for ``learn-nsrr01`` and 0.096 for ``learn-nsrr02``.

Output files include:

- **Connectivity Matrix** (TSV)

  - File: ``<Filename>_{wpli|dpli|aec}_convalue.tsv``
  - The connection strength between each pair of EEG channels, one row and one column per channel.

- **Connectivity Heatmap** (PNG)

  - File: ``<Filename>_{wpli|dpli|aec}_conheatmap.png``
  - Visual matrix of the TSV data.

- **Head Connectivity Plot** (PNG, optional)

  - File: ``<Filename>_{wpli|dpli|aec}_contopomap.png``
  - Saved only if a montage with ≥ 4 EEG channels is found.

- **Network Properties** (TSV, wPLI only, ≥ 32 channels)

  - File: ``<Filename>_wpli_net_properties_results.tsv``
  - Per-window values of characteristic path length, clustering coefficient, global efficiency, small-worldness, modularity, and mean participation coefficient. If minimally spanning tree mode is used, the selected threshold per window is also included.

- **Participation Coefficients** (TSV, wPLI only, ≥ 32 channels)

  - File: ``<Filename>_wpli_participation_coefficient_results.tsv``
  - Per-window participation coefficient for each individual channel.

.. note::

   Network Properties and Participation Coefficient files are generated only when **wPLI** is selected and at least **32** channels are used. With fewer channels, connectivity outputs are still produced, but network-property TSVs are skipped.

**The connectivity matrix of the example**

``learn-nsrr01_wpli_convalue.tsv``

.. code-block:: text

             EEG(sec)  EEG
   EEG(sec)  0.0       0.08789010423665175
   EEG       0.08789010423665175  0.0

.. image:: ./Analyze_EEG_connectivity/con_heatmap.png
   :width: 400
   :alt: The wPLI heatmap of learn-nsrr01, two channels, the connection between EEG and EEG(sec) near 0.09 on a scale from 0 to 0.30
   :align: center
.. rst-class:: center-caption

**Figure 1:** The connectivity heatmap ``learn-nsrr01_wpli_conheatmap.png`` written by the tool.

**Connectivity value ranges**

.. list-table::
   :widths: 18 82
   :header-rows: 1

   * - Measure
     - Range and interpretation
   * - wPLI
     - 0 to 1 (0 = no phase coupling; 1 = strong coupling)
   * - dPLI
     - 0 to 1 (0.5 = neutral; > 0.5 = leads; < 0.5 = lags)
   * - AEC
     - 0 to 1 (0 = no amplitude envelope correlation; 1 = strong coupling)

**Head connectivity plot elements**

.. list-table::
   :widths: 18 82
   :header-rows: 1

   * - Element
     - Description
   * - Nodes
     - EEG channels (connected = filled black; unconnected = white)
   * - Edges
     - wPLI & AEC: single color (darker means stronger); dPLI: gradient red -> purple -> blue (red = leader, blue = lagger)
   * - Styling
     - Edge thickness and opacity scale with connection strength

Troubleshooting
---------------

**A file has a red or amber mark in "Input Files"**

The check of its annotation file found a problem to fix (red) or a note (amber). Point at the file to read what was found and what to do (see :ref:`annotation_check`).

**The run stops with fewer than 2 channels or 2 valid epochs**

Select at least two EEG channels in "Input Files". The channels marked as non-brain or bad by EEGInspector are removed, and the excluded events and the scope chosen in "Filter Settings" can leave fewer than two epochs. Choose more sleep stages, a longer segment or fewer excluded events.

**No head connectivity plot is written**

The plot needs at least 4 EEG channels whose names are found in a standard montage (e.g. ``F3``, ``C4``, ``O1``).

**No network properties are written**

They are written only with wPLI and at least 32 channels.

**"Missing Path" when clicking "Run"**

Choose an output folder in "Output Files", or check "Save the output files in the folder of each recording".

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Filter Settings**

The frequency bands are "Full frequency band (0.16–30 Hz)", "Delta (0.16–4 Hz)", "Theta (4–8 Hz)", "Alpha (8–13 Hz)", "Beta (13–30 Hz)" and "Custom frequency band". The filter is an IIR bandpass of order 6, a Butterworth design in second-order-section (SOS) form, applied with bidirectional zero-phase filtering. The requested magnitude response is preserved and there is no phase distortion. The order is halved internally before the forward and backward passes.

**Network properties**

When wPLI is selected and at least 32 channels are used, the tool computes graph metrics from the wPLI connectivity matrices to characterize network efficiency, integration, segregation, and small-world organization [5].

- **Minimally spanning tree** (recommended): finds the smallest threshold that keeps the network fully connected.
- **Custom threshold**: retains the top X fraction of strongest edges (value between 0 and 1, "Threshold value", default 0.05, the top 5 %).

**Montage Handling**

- Montage is automatically selected from MNE built-ins.
- For HydroCel 128/129, face/neck sensors are removed to clean up the layout.

**Display Thresholds**

Default thresholds for plotting

**wPLI:**

- neutral_min = 0.05 (ignore below)
- moderate_min = 0.10 (thin & faint)
- strong_min = 0.20 (thick & dark)
- max_val = 0.40 (for opacity scaling)

**dPLI (bias = dPLI − 0.5):**

- neutral_abs = 0.01 (ignore below)
- moderate_abs = 0.02 (thin & faint)
- strong_abs = 0.08 (thick & dark)
- max_abs = 0.25 (for opacity scaling)

**AEC:**

- neutral_min = 0.10 (ignore below)
- moderate_min = 0.20 (thin & faint)
- strong_min = 0.35 (thick & dark)
- max_val = 0.60 (for opacity scaling)

**The modules**

The process of the tool reads the recordings with :ref:`module_psgreader`, removes the channels marked as non-brain or bad by EEGInspector with :ref:`module_removechannelartefact`, keeps the segment chosen with "Trim the signal" with :ref:`module_trimsignal`, resamples the signals above 250 Hz to 250 Hz with :ref:`module_resample` and filters them with :ref:`module_filtersignal`. The excluded events are set to NaN by :ref:`module_resetsignalartefact`, the stages are selected by :ref:`module_sleepstageevents`, the signals of the stages or of the chosen annotations are made by :ref:`module_signalsfromevents` and cut into epochs by :ref:`module_epochsignal`. The connectivity is computed by :ref:`module_wpliconnectivity`, :ref:`module_dpliconnectivity` or :ref:`module_aecconnectivity`, the matrix and the plots are written by :ref:`module_connectivitydetails` and the network properties by :ref:`module_networkproperties`.

References
----------

[1] Stam, C. J., & van Straaten, E. C. W. (2012). Go with the flow: Use of a directed phase lag index (dPLI) to characterize patterns of phase relations in a large-scale model of brain dynamics. NeuroImage, 62(3), 1415–1428. https://doi.org/10.1016/j.neuroimage.2012.05.050

[2] Vinck, M., Oostenveld, R., van Wingerden, M., Battaglia, F., & Pennartz, C. M. A. (2011). An improved index of phase-synchronization for electrophysiological data in the presence of volume-conduction, noise and sample-size bias. NeuroImage, 55(4), 1548–1565. https://doi.org/10.1016/j.neuroimage.2011.01.055

[3] Hipp, J. F., Hawellek, D. J., Corbetta, M., Siegel, M., & Engel, A. K. (2012). Large-scale cortical correlation structure of spontaneous oscillatory activity. Nature Neuroscience, 15(6), 884–890. https://doi.org/10.1038/nn.3101

[4] Duclos, C., Maschke, C., Mahdid, Y., Nadin, D., Rokos, A., Arbour, C., Badawy, M., Létourneau, J., Owen, A. M., Plourde, G., & Blain-Moraes, S. (2022). Brain responses to propofol in advance of recovery from coma and disorders of consciousness: A preliminary study. American Journal of Respiratory and Critical Care Medicine, 205(2), 171–182. https://doi.org/10.1164/rccm.202105-1223OC

[5] Rubinov, M., & Sporns, O. (2010). Complex network measures of brain connectivity: Uses and interpretations. NeuroImage, 52(3), 1059–1069. https://doi.org/10.1016/j.neuroimage.2009.10.003

Version history
---------------

* v2.3.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
    - Initial release of the tool.
* v2.5.0 : Distributed with CEAMS package version 7.4.0 — Snooz 1.0.0
    - Renamed to "Analyze EEG Functional Connectivity" for clarity.
    - Added error handling workflow for PSG loading from workspaces and display failed files in the UI.
    - Added error handling workflow for duplicated sleep stages.
* v2.7.1: Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
    - Added Amplitude Envelope Correlation (AEC) connectivity with leakage correction.
    - Added Network Properties analysis for wPLI (requires ≥ 32 channels), supporting minimum spanning tree or custom threshold approaches.
    - Added TSV exports for network properties and participation coefficients.
    - Fixed restoration of EEG connectivity settings from saved workspaces.
    - Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).
* v2.7.3 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
    - Redesigned the pages and the step descriptions of the tool, including those shared with other tools (Input Files, Events Exclusion, Annotation Selection). The references are in APA style, with a DOI link.
    - Corrected the name of step 2 (Events Exclusion).
    - Corrected the references of the introduction (numbering, year, volume and pages of Duclos et al., pages of Rubinov and Sporns) and the number of channels needed for the head connectivity plot (at least 4) and for the network properties (at least 32).
    - The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.
    - “Select all” and “Reset all files” in the “Events Exclusion” and “Annotation Selection” steps are faster with many files. With no file selected, the search and “Select all” act on the events of all the files, and the search ignores the case.
    - The “Input Files” step checks the annotations of each file, with a mark next to the file, a callout under the list and the button “Annotation validation report”. At “Run”, once the other settings are valid, the annotation files are read again and a window lists the files with a problem that may stop them with an error, instead of the question about missing annotation files and the table of sleep stage warnings. See :ref:`annotation_check`.

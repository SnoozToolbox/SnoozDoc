.. _modules:

Modules
=======

This guide documents all the necessary information needed to use the modules in the **CEAMSModules** package.
Modules are the building blocks of Snooz processes. Each module performs
a specific operation on signals, events, files, or parameters.

Modules are grouped by category as they appear in the Snooz Module Library.
Select a category below to browse module documentation.

How to use modules
------------------

1. In Snooz, go to **Dev Tools -> New process**.
2. Open the **Module Library** and enable the **CEAMSModules** package if needed.
3. Drag modules from a category onto the process canvas.
4. Connect module inputs and outputs to define your analysis pipeline.
5. Configure each module via its **Settings** tab and run the process.

For a hands-on introduction to processes and modules, see :doc:`/dev_guide/explore_ex`.

Categories
----------

.. toctree::
   :maxdepth: 2
   :caption: Module categories:

   connectivity_analysis/index
   detectors/index
   events_analysis/index
   events_utilities/index
   files_i_o/index
   hypnogram_analysis/index
   parameters/index
   signal_processing/index
   statistics/index

All modules
-----------

.. list-table::
   :widths: 10 24 18 12 38
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - Item
     - Module
     - Category
     - Version
     - Description
   * - 1
     - :ref:`AEC Connectivity <module_aecconnectivity>`
     - Connectivity Analysis
     - 0.0.1
     - AEC Connectivity
   * - 2
     - :ref:`Dpli Connectivity <module_dpliconnectivity>`
     - Connectivity Analysis
     - 2.1.1
     - Computes per-epoch, surrogate-corrected Directed Phase Lag Index (dPLI) matrices from EEG epochs.
   * - 3
     - :ref:`Network Properties <module_networkproperties>`
     - Connectivity Analysis
     - 0.0.2
     - Network Properties
   * - 4
     - :ref:`Wpli Connectivity <module_wpliconnectivity>`
     - Connectivity Analysis
     - 2.1.1
     - Computes per-epoch, surrogate-corrected Weighted Phase Lag Index (wPLI) matrices from EEG epochs.
   * - 5
     - :ref:`A4Precise Events <module_a4preciseevents>`
     - Detectors
     - 2.0.0
     - Refines onset and duration of events detected by the a4 spindle detector.
   * - 6
     - :ref:`Amplitude Detector <module_amplitudedetector>`
     - Detectors
     - 2.0.0
     - Detects events based on the absolute signal amplitude.
   * - 7
     - :ref:`Amplitude Var Detector <module_amplitudevardetector>`
     - Detectors
     - 2.0.0
     - Detects events based on maximum amplitude variation in a narrow time windows.
   * - 8
     - :ref:`Detection View <module_detectionview>`
     - Detectors
     - 2.1.0
     - Organizes detection information and saves it into the cache in order to plot it.
   * - 9
     - :ref:`Oxygen Desaturation Detector <module_oxygendesatdetector>`
     - Detectors
     - 2.8.0
     - Analyzes the oxygen channel, detect oxygen desaturations and export oxygen saturation report.
   * - 10
     - :ref:`REMs Detection Yasa <module_remsdetectionyasa>`
     - Detectors
     - 4.0.2
     - Detects Rapid Eye Movements (REMs) in EOG sleep recordings using YASA REM detection algorithm.
   * - 11
     - :ref:`Slow Wave Detector <module_slowwavedetector>`
     - Detectors
     - 2.5.0
     - Detects slow wave events based on the Carrier method.
   * - 12
     - :ref:`Spectral Detector <module_spectraldetector>`
     - Detectors
     - 2.2.0
     - Detects events based on the spectrum.
   * - 13
     - :ref:`Spindle Detector A7 <module_spindledetectora7>`
     - Detectors
     - 3.1.0
     - Detects spindles based on the a7 algorithm.
   * - 14
     - :ref:`Spindle Detector Sumo <module_spindledetectorsumo>`
     - Detectors
     - 3.1.1
     - Detects spindles based on the SUMO deep learning algorithm.
   * - 15
     - :ref:`Event Sleep Report <module_eventsleepreport>`
     - Events Analysis
     - 2.3.0
     - Generates event sleep report.
   * - 16
     - :ref:`Event Temporal Link <module_eventtemporallink>`
     - Events Analysis
     - 2.0.0
     - Generates temporal links listed in the input temporal_links.
   * - 17
     - :ref:`Artifact Details <module_artifactdetails>`
     - Events Utilities
     - 0.0.0
     - Computes artifact characteristics on the filtered EEG and exports a cohort report.
   * - 18
     - :ref:`Connectivity Details <module_connectivitydetails>`
     - Events Utilities
     - 2.0.1
     - Saving connectivity results  to disk.
   * - 19
     - :ref:`Define Event Group <module_defineeventgroup>`
     - Events Utilities
     - 2.0.1
     - Defines groups to events.
   * - 20
     - :ref:`Discard Events <module_discardevents>`
     - Events Utilities
     - 2.1.1
     - Discards too long, too short or events that occur during artefacts.
   * - 21
     - :ref:`Drop/Rename Events <module_droprenameevents>`
     - Events Utilities
     - 2.1.0
     - Drops events and/or rename events group and/or name.
   * - 22
     - :ref:`Event Combine <module_eventcombine>`
     - Events Utilities
     - 2.2.0
     - Combines two lists of events, with or without selection.
   * - 23
     - :ref:`Event Compare <module_eventcompare>`
     - Events Utilities
     - 2.0.1
     - Compares two sets of events .
   * - 24
     - :ref:`Event Creator <module_eventcreator>`
     - Events Utilities
     - 2.1.0
     - Creates a pandas Dataframe of events.
   * - 25
     - :ref:`Event Subdivision <module_eventsubdivision>`
     - Events Utilities
     - 1.0.2
     - Event Subdivision
   * - 26
     - :ref:`Events Splitter <module_eventssplitter>`
     - Events Utilities
     - 2.0.0
     - Used to split too long events.
   * - 27
     - :ref:`Extend Events <module_extendevents>`
     - Events Utilities
     - 2.0.1
     - Extend or shrink events by a percentage of their duration, applied to each side.
   * - 28
     - :ref:`Filter Events <module_filterevents>`
     - Events Utilities
     - 2.0.0
     - Selects  events from specific sleep stages.
   * - 29
     - :ref:`Performance By Event <module_performancebyevent>`
     - Events Utilities
     - 2.0.1
     - Compares two sets of events .
   * - 30
     - :ref:`PSA Pics Generator <module_psapicsgenerator>`
     - Events Utilities
     - 2.1.2
     - Used to generate figures of Power Spectral Analysis (PSA) data from PSA report files.
   * - 31
     - :ref:`REMs Details <module_remsdetails>`
     - Events Utilities
     - 2.3.1
     - Averages REMs events characteristics such as duration, amplitude and density per stage and sleep cycle.
   * - 32
     - :ref:`REMs to mini-epochs <module_remseventstominiepochs>`
     - Events Utilities
     - 0.0.1
     - REMs to mini-epochs
   * - 33
     - :ref:`Replace Event In Signals <module_replaceeventinsignals>`
     - Events Utilities
     - 2.2.0
     - Inserts samples from event dataframe inside a signals.
   * - 34
     - :ref:`Scoring Completeness <module_scoringcompleteness>`
     - Events Utilities
     - 2.0.0
     - Evaluates if the scoring (events) is unique, complete and specific to the sleep staging.
   * - 35
     - :ref:`Signals From Events <module_signalsfromevents>`
     - Events Utilities
     - 4.1.0
     - Manages a list of SignalModel from specific events during a recording.
   * - 36
     - :ref:`Sleep Stage Events <module_sleepstageevents>`
     - Events Utilities
     - 2.1.0
     - Creates a list of event from specific sleep stages during a recording.
   * - 37
     - :ref:`Sleep Stage Rename <module_sleepstagerename>`
     - Events Utilities
     - 2.0.1
     - Renames sleep stage annotation.
   * - 38
     - :ref:`Slow Wave Pics Generator <module_slowwavepicsgenerator>`
     - Events Utilities
     - 3.1.1
     - Used to generate pictures of slow wave events.
   * - 39
     - :ref:`Slow Waves Details <module_slowwavesdetails>`
     - Events Utilities
     - 2.6.0
     - Averages slow wave events characteristics such as duration, amplitude, frequency and so on per stage and sleep cycle.
   * - 40
     - :ref:`Spindles Details <module_spindlesdetails>`
     - Events Utilities
     - 2.5.0
     - Computes spindles events characteristics such as duration, amplitude, frequency and so on.
   * - 41
     - :ref:`Windows To Samples <module_windowstosamples>`
     - Events Utilities
     - 2.0.0
     - Converts information based on windows (i.e. RMS energy) into a time series.
   * - 42
     - :ref:`Channel Dictionary Writer <module_channeldictionarywriter>`
     - Files I/O
     - 0.0.0
     - Writes the channel dictionary with the new names, and the report of the recordings.
   * - 43
     - :ref:`Csv Reader Master <module_csvreadermaster>`
     - Files I/O
     - 2.1.2
     - Reads events from a CSV file.
   * - 44
     - :ref:`Detections Cohort Review <module_detectionscohortreview>`
     - Files I/O
     - 2.1.2
     - Reads the spindle/sw output files and generates the "Detected events cohort report" file clean or transposed.
   * - 45
     - :ref:`Domino Converter <module_dominoconverter>`
     - Files I/O
     - 2.1.2
     - Converts DOMINO annotation files (ASCII) in one Snooz .tsv annotation file.
   * - 46
     - :ref:`EDF Annotations Reader <module_edfannotationsreader>`
     - Files I/O
     - 2.0.4
     - Used to read the EDF Annotations signal and create a pandas dataframe with the events.
   * - 47
     - :ref:`Edf Xml Reader <module_edfxmlreader>`
     - Files I/O
     - 2.1.0
     - Reads events from a EDF.XML file.
   * - 48
     - :ref:`Edf Xml Reader Master <module_edfxmlreadermaster>`
     - Files I/O
     - 2.1.0
     - Reads events from a EDF.XML files or .XML files.
   * - 49
     - :ref:`Edf Xml Writer <module_edfxmlwriter>`
     - Files I/O
     - 2.0.1
     - Creates an XML file based on compumedic format.
   * - 50
     - :ref:`Event Reader <module_eventreader>`
     - Files I/O
     - 3.0.1
     - Reads events from a Tsv file.
   * - 51
     - :ref:`Foundation Model Export <module_foundationmodelexport>`
     - Files I/O
     - 0.0.0
     - Writes the file of one recording for a foundation model.
   * - 52
     - :ref:`Json Path Editor Master <module_jsonpatheditormaster>`
     - Files I/O
     - 2.0.3
     - Edits JSON files by replacing paths within the JSON structure.
   * - 53
     - :ref:`PSA Cohort Review <module_psacohortreview>`
     - Files I/O
     - 2.6.2
     - Reads the PSA output file and generates the PSA file clean or transposed.
   * - 54
     - :ref:`PSGReader <module_psgreader>`
     - Files I/O
     - 2.6.0
     - Reads a PSG file.
   * - 55
     - :ref:`PSGWriter <module_psgwriter>`
     - Files I/O
     - 2.3.2
     - Writes a PSG file.
   * - 56
     - :ref:`Rename File List <module_renamefilelist>`
     - Files I/O
     - 2.1.2
     - Renames files based on input parameters such as prefix.
   * - 57
     - :ref:`Sleep Stages Importer <module_sleepstagesimporter>`
     - Files I/O
     - 2.1.3
     - Imports sleep stages from a textfile into the sleep_stages dataframe.
   * - 58
     - :ref:`TSV Validator Master <module_tsvvalidatormaster>`
     - Files I/O
     - 2.0.2
     - Validates TSV files by checking their encoding and structure.
   * - 59
     - :ref:`Tsv Writer <module_tsvwriter>`
     - Files I/O
     - 2.1.0
     - Saves events to a CSV file.
   * - 60
     - :ref:`Hypnogram <module_hypnogram>`
     - Hypnogram Analysis
     - 2.1.0
     - Displays in the results view an hypnogram and its sleep cycles.
   * - 61
     - :ref:`Sleep Bouts <module_sleepbouts>`
     - Hypnogram Analysis
     - 2.1.1
     - Supports sleep bouts operations within a Snooz process.
   * - 62
     - :ref:`Sleep Cycles Delimiter <module_sleepcyclesdelimiter>`
     - Hypnogram Analysis
     - 2.6.3
     - Compute the sleep cycles.
   * - 63
     - :ref:`Sleep Report <module_sleepreport>`
     - Hypnogram Analysis
     - 2.2.0
     - Generates a sleep report in CSV file.
   * - 64
     - :ref:`Alias Signals <module_aliassignals>`
     - Parameters
     - 2.3.0
     - Extract only the signals with a specific Alias.
   * - 65
     - :ref:`Constant <module_constant>`
     - Parameters
     - 2.1.0
     - Passes a value to the next node.
   * - 66
     - :ref:`Create Dictionary <module_createdict>`
     - Parameters
     - 2.0.2
     - Transforms key-value inputs into a dictionary output while preserving the original value.
   * - 67
     - :ref:`Create List of Group Name <module_createlistofgroupname>`
     - Parameters
     - 2.0.2
     - Creates a list of tuples that has two values of group and name.
   * - 68
     - :ref:`Create Tuple <module_createtuple>`
     - Parameters
     - 2.0.2
     - Creates a tuple from two input values.
   * - 69
     - :ref:`Dictionary <module_dictionary>`
     - Parameters
     - 2.0.0
     - Returns a value based on a key received in input.
   * - 70
     - :ref:`String Manip <module_stringmanip>`
     - Parameters
     - 2.0.0
     - Allows string manipulaiton.
   * - 71
     - :ref:`Apply Channel Mapping <module_applychannelmapping>`
     - Signal Processing
     - 0.0.0
     - Keeps the channels of a recording whose names are in the channel dictionary.
   * - 72
     - :ref:`Channel Checks <module_channelchecks>`
     - Signal Processing
     - 0.0.0
     - Checks the channels of a recording before they are used.
   * - 73
     - :ref:`Epoch Signal <module_epochsignal>`
     - Signal Processing
     - 2.0.1
     - Segments EEG signals into overlapping or non-overlapping epochs of fixed duration.
   * - 74
     - :ref:`Filter Signal <module_filtersignal>`
     - Signal Processing
     - 2.2.0
     - Applies a FIR/IIR filter to EEG signals.
   * - 75
     - :ref:`Ica Components <module_icacomponents>`
     - Signal Processing
     - 2.1.1
     - Find components of a signal with idependant component analysis.
   * - 76
     - :ref:`Ica Restore <module_icarestore>`
     - Signal Processing
     - 2.1.0
     - Reconstructs signal from ICA components.
   * - 77
     - :ref:`Invert Signals <module_invertsignals>`
     - Signal Processing
     - 2.1.0
     - Inverts signals.
   * - 78
     - :ref:`IRASA YASA <module_irasayasa>`
     - Signal Processing
     - 0.0.2
     - Spectral power decomposition using IRASA algorithm.
   * - 79
     - :ref:`Moving RMS <module_movingrms>`
     - Signal Processing
     - 2.0.0
     - Computes RMS value on a moving window.
   * - 80
     - :ref:`PSA Compilation FOOOF <module_psacompilationfooof>`
     - Signal Processing
     - 0.2.1
     - Analyses and reports the PSD output designed specifically for FOOOF analysis.
   * - 81
     - :ref:`Remove Channel Artefact <module_removechannelartefact>`
     - Signal Processing
     - 2.0.1
     - Removes full-channel artefacts from signals and events.
   * - 82
     - :ref:`Resample <module_resample>`
     - Signal Processing
     - 3.0.0
     - Resamples a signal.
   * - 83
     - :ref:`Rescale Signal <module_rescalesignal>`
     - Signal Processing
     - 2.2.0
     - Creates a list of dictionaries with the channels from specific epochs during a recording.
   * - 84
     - :ref:`Reset Signal Artefact <module_resetsignalartefact>`
     - Signal Processing
     - 2.3.0
     - Resets the signal that occurs during an artefact.
   * - 85
     - :ref:`Score Sleep Stages YASA <module_yasasleepstaging>`
     - Signal Processing
     - 2.2.1
     - Automatic sleep stage classification using YASA's machine learning model.
   * - 86
     - :ref:`Stft <module_stft>`
     - Signal Processing
     - 2.3.0
     - Computes the STFT on the signal split into sliding windows.
   * - 87
     - :ref:`Subtract Signals <module_subtractsignals>`
     - Signal Processing
     - 2.1.0
     - Subtracts signals from a specific channel from the signals of a list of channels.
   * - 88
     - :ref:`Trim Signal <module_trimsignal>`
     - Signal Processing
     - 2.0.2
     - Trims continuous/discontinuous signal segments and their associated events to a time window defined by.
   * - 89
     - :ref:`Mutual Info <module_mutualinfo>`
     - Statistics
     - 2.1.0
     - Finds the mutual information between two lists of signals.
   * - 90
     - :ref:`PSA Compilation <module_psacompilation>`
     - Statistics
     - 2.3.0
     - Analyses and reports the PSD output.
   * - 91
     - :ref:`PSA on Events <module_psaonevents>`
     - Statistics
     - 3.4.0
     - Compiles the PSA run on selected events.
   * - 92
     - :ref:`Signal Stats <module_signalstats>`
     - Statistics
     - 2.0.2
     - Computes the mean and standard deviation of the input signals per epoch, per channel.
   * - 93
     - :ref:`Sleep Staging Export Results <module_sleepstagingexportresults>`
     - Statistics
     - 2.0.1
     - Processes and visualizes sleep staging results.
   * - 94
     - :ref:`Slow Wave Classifier <module_slowwaveclassifier>`
     - Statistics
     - 2.2.3
     - Classifies slow wave events based on a gaussian mixture.
   * - 95
     - :ref:`Threshold Computation <module_thresholdcomputation>`
     - Statistics
     - 2.1.1
     - Computes the value to threshold (i.e. µV) from a signals (i.e. EEG time series)

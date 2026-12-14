Events Utilities
================

.. toctree::
   :maxdepth: 1

   ArtifactDetails
   ConnectivityDetails
   DefineEventGroup
   DiscardEvents
   DropRenameEvents
   EventCombine
   EventCompare
   EventCreator
   EventSubdivision
   EventsSplitter
   ExtendEvents
   FilterEvents
   PerformanceByEvent
   PSAPicsGenerator
   REMsDetails
   REMsEventsToMiniEpochs
   ReplaceEventInSignals
   ScoringCompleteness
   SignalsFromEvents
   SleepStageEvents
   SleepStageRename
   SlowWavePicsGenerator
   SlowWavesDetails
   SpindlesDetails
   WindowsToSamples

Quick reference
---------------

.. list-table::
   :widths: 25 15 60
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - Module
     - Version
     - Description
   * - :ref:`Artifact Details <module_artifactdetails>`
     - 0.0.0
     - Computes artifact characteristics on the filtered EEG and exports a cohort report.
   * - :ref:`Connectivity Details <module_connectivitydetails>`
     - 2.0.1
     - Saving connectivity results  to disk.
   * - :ref:`Define Event Group <module_defineeventgroup>`
     - 2.0.1
     - Defines groups to events.
   * - :ref:`Discard Events <module_discardevents>`
     - 2.1.1
     - Discards too long, too short or events that occur during artefacts.
   * - :ref:`Drop/Rename Events <module_droprenameevents>`
     - 2.1.0
     - Drops events and/or rename events group and/or name.
   * - :ref:`Event Combine <module_eventcombine>`
     - 2.2.0
     - Combines two lists of events, with or without selection.
   * - :ref:`Event Compare <module_eventcompare>`
     - 2.0.1
     - Compares two sets of events .
   * - :ref:`Event Creator <module_eventcreator>`
     - 2.1.0
     - Creates a pandas Dataframe of events.
   * - :ref:`Event Subdivision <module_eventsubdivision>`
     - 1.0.2
     - Event Subdivision
   * - :ref:`Events Splitter <module_eventssplitter>`
     - 2.0.0
     - Used to split too long events.
   * - :ref:`Extend Events <module_extendevents>`
     - 2.0.1
     - Extend or shrink events by a percentage of their duration, applied to each side.
   * - :ref:`Filter Events <module_filterevents>`
     - 2.0.0
     - Selects  events from specific sleep stages.
   * - :ref:`Performance By Event <module_performancebyevent>`
     - 2.0.1
     - Compares two sets of events .
   * - :ref:`PSA Pics Generator <module_psapicsgenerator>`
     - 2.1.2
     - Used to generate figures of Power Spectral Analysis (PSA) data from PSA report files.
   * - :ref:`REMs Details <module_remsdetails>`
     - 2.3.1
     - Averages REMs events characteristics such as duration, amplitude and density per stage and sleep cycle.
   * - :ref:`REMs to mini-epochs <module_remseventstominiepochs>`
     - 0.0.1
     - REMs to mini-epochs
   * - :ref:`Replace Event In Signals <module_replaceeventinsignals>`
     - 2.2.0
     - Inserts samples from event dataframe inside a signals.
   * - :ref:`Scoring Completeness <module_scoringcompleteness>`
     - 2.0.0
     - Evaluates if the scoring (events) is unique, complete and specific to the sleep staging.
   * - :ref:`Signals From Events <module_signalsfromevents>`
     - 4.1.0
     - Manages a list of SignalModel from specific events during a recording.
   * - :ref:`Sleep Stage Events <module_sleepstageevents>`
     - 2.1.0
     - Creates a list of event from specific sleep stages during a recording.
   * - :ref:`Sleep Stage Rename <module_sleepstagerename>`
     - 2.0.1
     - Renames sleep stage annotation.
   * - :ref:`Slow Wave Pics Generator <module_slowwavepicsgenerator>`
     - 3.1.1
     - Used to generate pictures of slow wave events.
   * - :ref:`Slow Waves Details <module_slowwavesdetails>`
     - 2.6.0
     - Averages slow wave events characteristics such as duration, amplitude, frequency and so on per stage and sleep cycle.
   * - :ref:`Spindles Details <module_spindlesdetails>`
     - 2.5.0
     - Computes spindles events characteristics such as duration, amplitude, frequency and so on.
   * - :ref:`Windows To Samples <module_windowstosamples>`
     - 2.0.0
     - Converts information based on windows (i.e. RMS energy) into a time series.

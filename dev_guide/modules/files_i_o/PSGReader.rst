.. _module_psgreader:

PSGReader
=========

**Module name:** ``PSGReader``

**Package:** CEAMSModules 7.6.0

**Version:** 2.6.0

Overview
--------

PSGReader reads a PSG file.

Inputs
------

.. list-table::
   :widths: 25 20 15 50
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - Input
     - Format
     - Default
     - Description
   * - ``files``
     - — EDF, STS, Natus
     - — None
     - Each file contains a montage and a list of channel to process.
   * - ``alias``
     - —
     - — None
     - Channels alias to use for this process

Outputs
-------

.. list-table::
   :widths: 25 20 65
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - Output
     - Format
     - Description
   * - ``filename``
     - string
     - The name of the current PSG file.
   * - ``signals``
     - List of SignalModel
     - | List of signal with dictionary of channels with SignalModel with
       | properties :
       | name: The name of the channel
       | samples: The samples of the signal
       | alias: The alias of the channel
       | sample_rate: The sample rate of the signal
       | start_time: The start time of the recording
       | montage_index: The index of the montage used for this signal
       | is_modified: Value caracterizing if the signal as been modify
       | from the original
   * - ``events``
     - Pandas DataFrame (columns=['group','name','start_sec','duration_sec','channels'])
     - Events list.
   * - ``sleep_stages``
     - Pandas DataFrame (columns=['group','name','start_sec','duration_sec','channels'])
     - Sleep stages list.
   * - ``subject_info``
     - dict
     - | filename : Recording filename without path and extension.
       | id1 : Identification 1
       | id2 : Identification 2
       | first_name : first name of the subject recorded
       | last_name : last name of the subject recorded

Annotation check in a tool
--------------------------

In Step ``1 - Input Files`` of a tool, the settings view of PSGReader checks the annotations of each file when it is added, and again at **Run** (see :ref:`annotation_check`). The Snooz .tsv annotation file of an EDF file is checked as **Validate Snooz Annotation File** checks it.

* The module option ``sleep_stages_needed`` tells whether the tool needs the sleep stages of the files. Its default is ``"1"``. Set it to ``"0"`` in the ``module_options`` of the PSGReader node, in the JSON file of a tool that makes the sleep stages or does not use them. A file without sleep stages is then not a problem.
* A step can change it while the tool is open with ``set_sleep_stages_needed(needed)`` of the settings view, as **Detect REM events with YASA** does for a scored or unscored detection.
* A tool that cannot run a file without sleep stages sets ``valid_stage_mandatory = True`` in its "Input Files" step (``CEAMSTools.PowerSpectralAnalysis.InputFilesStep.InputFilesStep``). **Run** then stops at a file without sleep stages.
* The window of the files with a problem is shown by ``on_confirm_run`` of the settings view. **Run** calls ``on_confirm_run`` of each settings view once the settings of all the steps are valid (``on_validate_settings``), so no other message follows the answer. A step can use it for its own last question. It returns ``False`` to cancel the run.

Automatic selection in a tool
-----------------------------

The module option ``automatic_selection`` adds the check box "Automatic selection" at the right of the title "Montages" of the settings view. Ticked, it selects one montage of each file and all its channels, for a tool that reads a whole cohort without a selection by the user.

* Set it to ``"1"`` (ticked) or ``"0"`` (not ticked) in the ``module_options`` of the PSGReader node, in the JSON file of the tool. A tool without this option in its JSON file does not show the check box.
* A step can tick it with ``automatic_selection_checkbox.setChecked(True)`` of the settings view.
* The montage follows a rule of the sleep technicians, about the EEG reference. A file with one montage gives this montage. Otherwise, an EDF file gives its first montage, and a NATUS recording its second montage (the first one holds the raw inputs of the amplifier). A Stellate recording gives its first montage, or its second one when the first has the channel A2-A1 or M2-M1.
* The tools :ref:`MapChannelsToModalities` and :ref:`ExportPSGForFoundationModels` use it.

Usage in a process
------------------

1. Open **Dev Tools -> New process** in Snooz.
2. In the Module Library, find **PSGReader** under the **Files I/O** category.
3. Drag the module onto the process canvas.
4. Connect the required inputs from upstream modules (or set values in the **Settings** tab).
5. Connect outputs to downstream modules as needed.
6. Double-click the module to configure parameters in the **Settings** tab.
7. Run the process and inspect results in the **Results** tab.

.. note::

   For general guidance on building processes with modules, see :doc:`/dev_guide/explore_ex`.

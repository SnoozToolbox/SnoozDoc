Files I/O
=========

.. toctree::
   :maxdepth: 1

   ChannelDictionaryWriter
   CsvReaderMaster
   DetectionsCohortReview
   DominoConverter
   EDFAnnotationsReader
   EdfXmlReader
   EdfXmlReaderMaster
   EdfXmlWriter
   EventReader
   FoundationModelExport
   JsonPathEditorMaster
   PSACohortReview
   PSGReader
   PSGWriter
   RenameFileList
   SleepStagesImporter
   TSVValidatorMaster
   TsvWriter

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
   * - :ref:`Channel Dictionary Writer <module_channeldictionarywriter>`
     - 0.0.0
     - Writes the channel dictionary with the new names, and the report of the recordings.
   * - :ref:`Csv Reader Master <module_csvreadermaster>`
     - 2.1.2
     - Reads events from a CSV file.
   * - :ref:`Detections Cohort Review <module_detectionscohortreview>`
     - 2.1.2
     - Reads the spindle/sw output files and generates the "Detected events cohort report" file clean or transposed.
   * - :ref:`Domino Converter <module_dominoconverter>`
     - 2.1.2
     - Converts DOMINO annotation files (ASCII) in one Snooz .tsv annotation file.
   * - :ref:`EDF Annotations Reader <module_edfannotationsreader>`
     - 2.0.4
     - Used to read the EDF Annotations signal and create a pandas dataframe with the events.
   * - :ref:`Edf Xml Reader <module_edfxmlreader>`
     - 2.1.0
     - Reads events from a EDF.XML file.
   * - :ref:`Edf Xml Reader Master <module_edfxmlreadermaster>`
     - 2.1.0
     - Reads events from a EDF.XML files or .XML files.
   * - :ref:`Edf Xml Writer <module_edfxmlwriter>`
     - 2.0.1
     - Creates an XML file based on compumedic format.
   * - :ref:`Event Reader <module_eventreader>`
     - 3.0.1
     - Reads events from a Tsv file.
   * - :ref:`Foundation Model Export <module_foundationmodelexport>`
     - 0.0.0
     - Writes the file of one recording for a foundation model.
   * - :ref:`Json Path Editor Master <module_jsonpatheditormaster>`
     - 2.0.3
     - Edits JSON files by replacing paths within the JSON structure.
   * - :ref:`PSA Cohort Review <module_psacohortreview>`
     - 2.6.2
     - Reads the PSA output file and generates the PSA file clean or transposed.
   * - :ref:`PSGReader <module_psgreader>`
     - 2.6.0
     - Reads a PSG file.
   * - :ref:`PSGWriter <module_psgwriter>`
     - 2.3.2
     - Writes a PSG file.
   * - :ref:`Rename File List <module_renamefilelist>`
     - 2.1.2
     - Renames files based on input parameters such as prefix.
   * - :ref:`Sleep Stages Importer <module_sleepstagesimporter>`
     - 2.1.3
     - Imports sleep stages from a textfile into the sleep_stages dataframe.
   * - :ref:`TSV Validator Master <module_tsvvalidatormaster>`
     - 2.0.2
     - Validates TSV files by checking their encoding and structure.
   * - :ref:`Tsv Writer <module_tsvwriter>`
     - 2.1.0
     - Saves events to a CSV file.

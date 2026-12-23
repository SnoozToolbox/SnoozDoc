
.. _tool_howtos:

=================
How Tos - Tool 
=================

To know what is the role of a tool in Snooz, see :ref:`technical_overview`.

Design the pages of your tool as described in :ref:`tool_design_howtos`.

.. contents::
   :local:

Before creating your own tool
==================================

- You need to have a properly configured development environment for Snooz. 
   - See :ref:`installation` for more details.
- Ensure that you have created your repository (e.g., my_snooz_repo) to manage your packages. 
   - See :ref:`run_snooz` for more details.
- You have already explored Snooz and have an understanding of its structure. 
   - See :ref:`explore_ex` for more details.

.. _How_to_create_a_tool:

How to create a tool
==================================
We use a command line to help create new tool. To access the terminal in VS Code, make sure to close Snooz beforehand. 

- In VS Code navigate to **Terminal -> New Terminal**
- Select your repository you forked from snooz-package-template (e.g. my_snooz_repo)
- Make sure the virtual environment **snooz_310_env** is activated (see :ref:`installation`)
- In the terminal type : ``python main_utils.py``
- Select **3- Create a tool**
- Fill the information to suit your design. If you make any mistakes, just repeat the steps and it will ask to overwrite the previous one.  If you need more information, see :ref:`info_tools`.


How to create a custom step
---------------------------
When using the ``main_utils.py`` Python script with the option **3- Create a tool**, make sure to answer **Y** to the prompt "Is this a custom step?"

How to create a configuration step
----------------------------------
TODO

How to use a module's settings page inside a step
-------------------------------------------------
When using the ``main_utils.py`` Python script with the option **3- Create a tool**, make sure to answer **N** to the prompt "Is this a custom step?"

The script will then ask for a **module_id** — this corresponds to the identifier field automatically generated when the module is instantiated in the tool's process view.
If the instance has not yet been created, you can leave this field empty and edit the JSON file later.

**Example:**

The tool **SleepCycleExport** from the CEAMS package includes a module's settings view at the steps ``2 - Cycle Definition``.
The step is described in the JSON file ``SleepCycleExport.json`` as follows:

.. code-block:: JSON

      {
         "name": "Cycle Definition",
         "description": "Define your sleep cycle.",
         "module_id": "4ae3d940-e282-414a-a1a7-c71f0a7acc98",
         "show_index": true
      },

The **module_id** can be found in the same ``SleepCycleExport.json`` file under the module definition, as shown below:

.. code-block:: JSON

      },
         "module": "CEAMSModules.SleepCyclesDelimiter",
         "identifier": "4ae3d940-e282-414a-a1a7-c71f0a7acc98",
         "pos_x": -204.20408163265301,
         "pos_y": -156.0453514739229,
         "activation_state": "activated",
         "package": {
            "package_name": "CEAMSModules"
      }

.. warning::

   If you change the module instance in the process view (e.g., delete and recreate it), make sure to update the **module_id** in the JSON file accordingly.
   
.. note::

   If multiple instances of the same module exist in the process view, you can distinguish them by their position or their connections.

   A useful tip is to temporarily modify the value of an input field by adding a unique keyword to identify the instance more easily.


How to add a picture to a step
======================================
A picture of a step (a diagram, or an illustration such as a simulated signal) is drawn by the code, in the colors of the theme. It is sharp on every screen and follows the light and dark themes. The rules are in the Pictures section of :ref:`tool_design_howtos`.

**Step 1 — Add a QLabel to your form**

In Qt Designer, put an empty QLabel (no text, no pixmap) where the picture goes, in a card with a small caption. Give it a clear name (for example ``illustration_label``).

**Step 2 — Write the drawing function**

The function paints the picture in a width x height area, in the colors of the palette. Simulate the signals with a fixed seed, so the picture is always the same; there is no recording and no data file in the package.

.. code-block:: python

   import numpy as np
   from qtpy import QtCore, QtGui

   def draw_example(painter, width, height, palette, font):
       """ Draw a simulated signal in a width x height area, in the colors of the theme (palette). """
       painter.setRenderHint(QtGui.QPainter.RenderHint.Antialiasing)
       time = np.linspace(0, 1, 400)
       signal = np.sin(2 * np.pi * 4 * time) + 0.3 * np.random.default_rng(1).normal(size=time.size)
       x = 10 + time * (width - 20)
       y = height / 2 - signal / np.abs(signal).max() * (height / 2 - 10)
       path = QtGui.QPainterPath(QtCore.QPointF(x[0], y[0]))
       for x_point, y_point in zip(x[1:], y[1:]):
           path.lineTo(x_point, y_point)
       painter.setPen(QtGui.QPen(palette.color(QtGui.QPalette.ColorRole.Link), 1.5))
       painter.drawPath(path)

**Step 3 — Paint it on the label**

In the same file, a small class paints the drawing on the label each time the label is painted, at the size of the label:

.. code-block:: python

   class ExampleDrawing(QtCore.QObject):
       """ Paints the illustration on its label, at the size of the label, when the label is painted. """
       def __init__(self, label):
           super().__init__(label)
           label.installEventFilter(self)

       def eventFilter(self, label, event):
           if event.type() == QtCore.QEvent.Type.Paint:
               painter = QtGui.QPainter(label)
               draw_example(painter, label.width(), label.height(), label.palette(), label.font())
               painter.end()
               return True
           return super().eventFilter(label, event)

In the ``__init__`` of the step, after ``setupUi``, give the label its drawing and its height (its width follows the page):

.. code-block:: python

   self._illustration = ExampleDrawing(self.illustration_label)
   self.illustration_label.setMinimumHeight(120)
   self.illustration_label.setMaximumHeight(120)

Keep the drawing file, like every file of the picture, in the folder of the tool.

The **Detect EEG Artifacts** tool draws its simulated artifacts this way (``artifact_drawing.py``), the **Classify Slow Waves** tool its histogram of transition frequencies (``classification_drawing.py``), and the **Visualize Slow Waves** tool the slow wave of its alignment settings (``alignment_drawing.py``).

**A picture of real outputs**

A picture of a real output of the tool that cannot be drawn without the data is a vector picture (SVG) in the folder of the step. It is saved in the colors of the light theme (``#333333`` for the texts, ``#2f5a93`` for the first color, ``#d62728`` for the second) and uses only paths, groups and texts. Show it with ``SvgPicture(label, path)`` (``SlowWaveImages/svg_picture.py``, copied into the folder of your tool), which replaces these colors by those of the theme. The **Visualize Slow Waves** tool shows its example pictures this way.

.. note::
   Do not use a PNG, JPG or Base64 picture: it does not follow the theme and is blurry on high-resolution screens.

How to add a resource to a step
======================================
TODO

How to Share Information Between Steps
======================================

The Snooz architecture allows information to be shared between custom steps in the step-by-step tool *before* the tool is run.  
This makes it possible to adapt default settings or perform validation checks based on the user's choices in previous steps.

The sharing process uses a **context dictionary** named ``_context_manager``.  
A custom step can modify values in this dictionary through its UI, and any other step that listens to the same context key will be notified of changes.  
The ``_context_manager`` is a dictionary that publishes updates via the ``PubSubManager`` whenever a value is modified.  
For more details, see :ref:`information`.

To modify the context dictionary
------------------------------------
Edit the Python file of the step that modifies the context dictionary (e.g., ``Step1.py``):

- Define the context key as a class attribute (e.g., ``context_choice = "choice"``).
- In the constructor, set the default value for that key in the ``_context_manager`` dictionary (inherited from ``BaseStepView``):  
     e.g., ``self._context_manager[self.context_choice] = "1"``
- Ensure the value of the key is kept in sync with the UI by updating it every time the user interacts with the interface.

To listen to the context dictionary
------------------------------------
Edit the Python file of the step that listens to the context dictionary (e.g., ``Step2.py``):

- Import the class of the step that modifies the context dictionary:  
     e.g., ``from CEAMSTools.Tool1.Step1Folder.Step1File import Step1Class``
- Update the ``on_topic_update`` function to respond to modifications of the context dictionary:
   .. code-block:: python

      def on_topic_update(self, topic, message, sender):
         if topic == self._context_manager.topic:
               if message == Step1Class.context_choice:  # key of the context dict
                  # Read the value of the key
                  context_value = self._context_manager[Step1Class.context_choice]
                  # Adapt the settings based on the value read

.. warning::
   If the communication between two steps is bidirectional, or if multiple steps need to listen to the same context key, the recommended strategy is to define the context key in a separate file (e.g., ``commons.py``).  
   This allows all relevant steps to write to the same dictionary.


Examples to look at
--------------------
The tool **PowerSpectralAnalysis** from the CEAMS package shares information between the steps ``SelectionStep`` and ``AnnotationsSelStep``.

For an example that uses a context key defined in a separate file, see the tool **ConvertEDFBrowser** from the CEAMS package.  
The steps ``InputFilesStep`` and ``GroupDefinition`` both write to the data model shared through the context manager.


.. _tool_page_structure:

How to write the documentation page of a tool
=============================================

Each tool has one page in the user guide, in ``user_guide/tools/<category>/``, at the same place as the tool in the menus of Snooz. Every page follows the same structure, so a user finds first how to run the tool, then the details and the algorithm.

The script ``scripts/generate_tool_docs.py`` creates the page of a new tool and adds it to the menu of its category. Replace the sections it writes with the ones below.

The sections of a page
----------------------

The title of the page is the name of the tool in Snooz. The label above the title is the folder name of the tool (``.. _MapChannelsToModalities:``). The sections come in this order, with these titles.

.. list-table::
   :widths: 25 75
   :header-rows: 1
   :align: left
   :class: left-align-caption wrap-table

   * - Section
     - What it says
   * - What it does and what you get
     - What the tool does in two or three sentences, then the files or the results it gives. No algorithm here.
   * - Before you start
     - The accepted files, with a link to :ref:`accepted_format`. The channels and the annotations the tool needs, and the tools to run first, with a link to their page.
   * - Run it step by step
     - One item per step of the tool, in the order of Snooz, with the name of the step in quotes ("Files"). The items are numbered as in the steps column of the tool. The introduction has no number, so the step after it is 1. Each item says what to do on the page, with the defaults that work for a first run, and shows a picture of the page. The introduction gets an item only when it has a setting to choose. A page shared by several tools ("Sleep Cycles", "Hours and Cycles") gets no item and no picture. Its settings are in "Settings and algorithm details", with a link to its own page when it has one.
   * - Results
     - Each file the tool writes, where it is written and how to read it (its columns or its content, with an example).
   * - Troubleshooting
     - The problems a user can meet with this tool. Each one starts with what the user sees, in bold (a message, a list that is not empty), then says what to do. The section ends with a link to :ref:`run_log`.
   * - Settings and algorithm details
     - Each setting with its default value and what it changes. Then how the tool computes its results, with links to the pages of the modules of its process.
   * - References, Version history
     - Two sections. The references in APA style, each with its DOI as a link. Then the versions of the tool (see below).

The label of "Run it step by step" is the label of the page followed by ``_run`` (``.. _MapChannelsToModalities_run:``), so a link can open the page at this section.

The texts
---------

* Write for a user who runs the tool for the first time. Explain a term the first time it is used.
* Write the names of the steps, pages, buttons and settings as in Snooz, in quotes ("Manage Channels", "Use the suggestions").
* No colon in the middle of a sentence. A list or several cases go in bullets, and a long section gets bold subheads.
* Name the kind of file ("the Snooz .tsv annotation file of an EDF file").
* The page can repeat a text of the tool, and adds what does not fit on the pages of the tool.

The examples and the pictures
-----------------------------

* The examples use the NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf``, with their Snooz .tsv annotation files (see :ref:`first_analysis`). Use no other recording.
* A picture shows the page of a step in the light theme, without the rest of the window. A path in a picture has no personal folder. Only the pages of the important settings get a picture.
* A figure of the algorithm is the picture drawn by the tool on its page, in the light theme, not an older picture.
* The pictures are in a folder named after the tool, next to its page. These are pictures of the documentation. The pictures shown inside a tool follow `How to add a picture to a step`_.

The version history
-------------------

* One entry per version of the tool distributed with a package, written ``* vX.Y.Z : Distributed with CEAMS package version A.B.C — Snooz Toolbox D.E.F``, with the changes as bullets under it.
* No duplicates. A general change of the user interface is said in a few words. A change of the tool can be detailed. An entry that a later version replaced is removed.

A page to start from
--------------------

The pages :ref:`MapChannelsToModalities` and :ref:`ExportPSGForFoundationModels` follow this structure. For a new tool, ``scripts/generate_tool_docs.py`` of the documentation writes this skeleton with TODOs, and the steps of the tool numbered as in Snooz.

.. code-block:: rst

   .. _MyTool:

   =======
   My Tool
   =======

   What it does and what you get
   -----------------------------

   Before you start
   ----------------

   .. _MyTool_run:

   Run it step by step
   -------------------

   Results
   -------

   Troubleshooting
   ---------------

   Settings and algorithm details
   ------------------------------

   References
   ----------

   Version history
   ---------------

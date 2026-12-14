.. _module_howtos:

=================
How Tos - Module 
=================

To know what is the role of a module in Snooz, see :ref:`technical_overview`.

Design the settings view of your module as described in :ref:`tool_design_howtos`.

.. contents::
   :local:

Before creating your own module
==================================

- You need to have a properly configured development environment for Snooz. 
   - See :ref:`installation` for more details.
- Ensure that you have created your repository (e.g., my_snooz_repo) to manage your packages. 
   - See :ref:`run_snooz` for more details.
- You have already explored Snooz and have an understanding of its structure. 
   - See :ref:`explore_ex` for more details. 

.. _How_to_create_a_module:

How to create a module
==================================
We use a command line tool to help create new modules. To access the terminal in VS Code, make sure to close Snooz beforehand. 

- In VS Code navigate to **Terminal -> New Terminal**
- Select your repository you forked from snooz-package-template (e.g. my_snooz_repo)
- Make sure the virtual environment **snooz_310_env** is activated (see :ref:`installation`)
- In the terminal type : ``python main_utils.py``
- Select **2- Create a module**
- Fill the information to suit your design. If you make any mistakes, just repeat the steps and it will ask to overwrite the previous one.  If you need more information, see :ref:`info_modules`.

As the message in the console mentions, there's a final step before you can use the module in a process. 
You need to generate the python files associated with the two .ui files of the module. 

In VS Code:

1. Find the new subfolder of your module in your package.
2. Right-click on file **Ui_[MODULE]ResultsView.ui**
3. Select **Compile Qt UI file**.
4. Repeat the process for the file **Ui_[MODULE]SettingsView.ui**

How to update a module
==================================
To modify the behavior of a module, you can modify the ``compute()`` function and adjust the module version according to these :ref:`Versioning Guidelines<versioning>`. 

To modify the inputs and outputs of a module, you need to update a few files. For a list of files included in the module structure, see  :ref:`info_modules`.

JSON file
-------------------------

The JSON file contains all the information related to a module—its name, label, category, inputs, outputs, etc. This is used by Snooz to know what to expect from the module.

Each input or output of the module is defined by a dictionnary as shown below : 

- **name** : The name of the input/output
- **value** : The default value of the input (ignored for outputs).
- **connections** : This is only ever filled when a module is part of a process, you can ignore it.
- **sub_plugs** : This is not use yet, you can ignore it.

To add or remove an input/output, simply add or remove a key-value pair from the ``inputs`` or ``outputs`` dictionary.

For an example of a JSON file, see :ref:`module_json_file`.

Module python file
-------------------------

The main module python file (referred :ref:`here<info_modules>` as [MODULE].py) contains the ``compute()`` function and interacts with the inputs/outputs of the module.  
To update the inputs/outputs properly you need to update 3 sections:

   1. The init function
   2. The ``compute()`` function parameters
   3. The code of the ``compute()`` function

1. The init function

In the init function, you'll have to remove/add the calls to the InputPlug/OutputPlug functions. 
These function calls are used to register the inputs and outputs to the engine that runs the process.

For example, let's remove the ``signal_1`` input and add an output called ``statistics``.

.. code-block:: python

   def __init__(self, **kwargs):
         """ Initialize ModuleA """
         super().__init__(**kwargs)
         if DEBUG: print('ModuleA.__init__')

         # Input plugs
         InputPlug('signal_1',self) # REMOVE THIS LINE
         InputPlug('signal_2',self)
         
         # Output plugs
         OutputPlug('signal',self)
         OutputPlug('statistics',self) # ADD THIS LINE

2. The compute function parameters

To update the ``compute()`` function, add or remove the necessary parameters. The ``compute()`` function of the class is called when the module is executed within a process. 
The parameters should match exactly (and be in the same order) as the inputs defined in the JSON file and registered in the init function.

For example, let's remove the input called ``signal_1`` and add an output called ``statistics``.

Change this:

.. code-block:: python

   def compute(self, signal_1,signal_2):
      ...
      return {'signal': output_signal}

To this:

.. code-block:: python

   def compute(self, signal_2):
      ...
      return {
         'signal': output_signal,
         'statitics': some_stats # ADD THIS KEY/VALUE PAIR
         }

3. The code of the ``compute()`` function

Ensure that you remove any code that references the removed parameter and add the necessary code to handle the new parameter within the ``compute()`` function.

Settings View
-------------------------

The Settings View is a user interface (UI) displayed in the **Settings** tab when the user double-clicks on a module in the process view.
It allows the user to interact with the module's input parameters through a UI.
This same view may also be used in the step-by-step interface of a tool. Modifying this settings view will also impact those tools.

For a complete description of the files involved in the Settings View, see :ref:`SettingsView Info<module_SettingsView_file>`.

This section will outline the checkpoints to update for your module.

Three files are involved:

- Ui_[MODULE]SettingsView.ui : An XML description of the UI, edited using Qt Designer.
- Ui_[MODULE]SettingsView.py : The python file generated from Ui_SettingsView.ui.
- [MODULE]SettingsView.py : The python file that links the Settings View UI to the module inputs.

**Add or remove an input**

Follow these guidelines depending on whether the input parameter is displayed in the Settings View UI:

- **To add a new input** : Add the input parameter in the UI if it is user-editable.
- **To remove an input** : Remove the input parameter from the UI if it was previously present. 

The modifications to the UI are as follows:

- Edit Ui_SettingsView.ui using Qt Designer.
- Save the changes.
- Compile the Ui_SettingsView.py file.

Handling the input parameter from the SettingsView.py :

- Add or remove the subscription in the constructor.
- Add or remove the call to the publisher in the ``on_apply_settings`` function.
- Add or remove the ping in the ``load_settings`` function.
- Add or remove the response to the ping in the ``on_topic_response`` function.

Modifying an output does not affect the Settings View.

For more details about the Settings View, see :ref:`SettingsView Info<module_SettingsView_file>` and :ref:`howto_settingsView`.

Results View
-------------------------

The Results View is a user interface displayed in the **Results** tab when the user double-clicks on a module in the process view.

Three files are involved:

- Ui_[MODULE]ResultsView.ui : An XML description of the UI, edited using Qt Designer.
- Ui_[MODULE]ResultsView.py : The python file generated from Ui_ResultsView.ui.
- [MODULE]ResultsView.py : The python file that links the Results View UI to the module cache.

Modifying an ouput that was displayed in the Results View has to be handled. See :ref:`howto_resultsView` for more details.

.. _howto_settingsView:

How to design the settings tab
====================================================================

The **Settings** tab is accessible by double-clicking on a module in the process view.  
It displays a user interface (UI) that allows the user to interact with the module's input parameters.

For a complete description of the files involved in the **Settings View**, see :ref:`SettingsView Info<module_SettingsView_file>`.

Three files are involved in desiging the **Settings View**:

- Ui_[MODULE]SettingsView.ui : An XML description of the UI, edited using Qt Designer.
- Ui_[MODULE]SettingsView.py : The python file generated from Ui_SettingsView.ui.
- [MODULE]SettingsView.py : The python file that links the Settings View UI to the module inputs.

You need first to decide which parameters the user may be able to edit from a UI.
Your module may not have user-editable parameters.  The inputs/outputs may be too complexe to be edited manually and must be connected to others modules.

**Module without user-editable paramaters**

If your module does not have any user-editable parameters, you will need to remove a few lines of code generated by the ``main_utils.py`` Python script used to create the module. 
The ``main_utils.py`` script (see :ref:`How to create a module<How_to_create_a_module>`) generates a valid **Settings View**, 
but all the fields are defined as user-editable text fields (e.g., the ``QLineEdit`` widget from Qt).

Follow these guidelines to create an empty **Settings View**:

- Ui_[MODULE]SettingsView.ui : This file should contain only an empty widget. Delete everything except the main container (i.e., ``QWidget``).

   .. image:: ./SettingsView_empty.png
      :width: 900
      :alt: Alternative text 

- Ui_[MODULE]SettingsView.py : Compile this file from the Ui_[MODULE]SettingsView.ui. Right-click on Ui_[MODULE]SettingsView.ui and select **Compile Qt UI File**.

- [MODULE]SettingsView.py : This class should inherit from ``BaseSettingsView`` and must implement the ``on_apply_settings`` and ``load_settings`` methods. However, since you won’t be using these methods, you can simply implement them with ``pass``.

   .. code-block:: python

      from qtpy import QtWidgets
      from PackageModules.Module.Ui_ModuleSettingsView import Ui_ModuleSettingsView
      from commons.BaseSettingsView import BaseSettingsView

      class ModuleSettingsView(BaseSettingsView, Ui_ModuleSettingsView, QtWidgets.QWidget):
         def __init__(self, parent_node, pub_sub_manager, **kwargs):
            super().__init__(**kwargs)
            self._parent_node = parent_node
            self._pub_sub_manager = pub_sub_manager
            # init UI
            self.setupUi(self)

         def load_settings(self):
            """ Called when the settingsView is opened by the user
            Ask for the settings to the publisher to display on the SettingsView 
            """
            pass

         def on_apply_settings(self):
            """ Called when the user clicks on "Run" or "Save workspace"
            """
            pass

**A SettingsView with user-editable parameters**

The ``main_utils.py`` python script used to create a module (see :ref:`How to create a module<How_to_create_a_module>`) generates a valid **SettingsView**.
However, all fields are initially defined as user-editable text fields (e.g., the ``QLineEdit`` widget from Qt).  

Ui_[MODULE]SettingsView.ui

To configure more appropriate fields, edit the **Ui_[MODULE]SettingsView.ui** file using Qt Designer. Right-click the file and select **Edit Qt UI File (designer)** to replace the widgets and define your parameters.
Explaining how Qt Designer works is beyond the scope of this documentation, but there are many tutorials available online. You can also refer to the CEAMS packages for several examples: https://github.com/SnoozToolbox/snooz-package-ceams.git.
Once you are satisfied with the UI of your Settings View, save the file and compile the Python version. Right-click on Ui_[MODULE]SettingsView.ui and select **Compile Qt UI File**.

[MODULE]SettingsView.py

You will need to update how the parameters of your new UI are read and written.
The **[MODULE]SettingsView.py** file generated by the ``main_utils.py`` script uses the ``setText`` method of the ``QLineEdit`` widget to write to the UI and the ``text()`` method to read from it.  
You will need to update these methods to those appropriate for the chosen ``QWidget``.

For a complete description of the files involved in the Settings View, see :ref:`SettingsView Info<module_SettingsView_file>`.

.. _howto_resultsView:

How to design the results tab
====================================================================
TODO

How to show information in the log tab
====================================================================
TODO

How to add an option to a module
====================================================================
TODO

How to change the state of a module
====================================================================
TODO

How to add a resource to a module
====================================================================
TODO

How to handle exceptions
====================================================================
In Snooz, when a module is executing we define two types of possible problems: 

- input problems
- runtime problems
 
The module is responsible for detecting these problems and raise the appropriate exception when they happens. 

The classes are imported as below : 

.. code-block:: python

   from commons.NodeInputException import NodeInputException
   from commons.NodeRuntimeException import NodeRuntimeException


NodeInputException
---------------------
An input problem occurs when an input module is not of the expected type. When this happens, the module must raise a ``NodeInputException``. 
A ``NodeInputException`` is considered a critical error and will stop the execution of Snooz.

This error typically occurs during the development phase, when the process has not yet been fully validated. 
It may result from an input parameter being poorly defined or modules in the process not being properly connected.

Once the process is integrated into a tool, any user-editable parameters should be validated before execution begins.

The best practice is to verify the type of the input parameters at the start of the ``compute()`` function in your module.

.. code-block:: python
   
   def compute(self, signal_1):
      # Make appropriate checks to input values
      if not isinstance(signal_1, dict):
         raise NodeInputException(self.identifier, "signal_1", "signal_1 must be a dictionary")

The ``NodeInputException`` class definition is :

.. code-block:: python

   from commons.NodeException import NodeException
   class NodeInputException(NodeException):
      def __init__(self, node_identifier, param_name, message, hint=None):
         super().__init__(node_identifier, param_name, message, hint)

Parameter Definition :

- **node_identifier**: Indicates which instance of a module is responsible for generating the exception, this is useful when you have multiple instances of the same module inside a process.
- **param_name**: The label of the input parameter.
- **message**: The string to be displayed in the log for the user.
- **hint** (optional): What the user can do, shown as "What to do" (see :ref:`module_error_hint`).


NodeRuntimeException
---------------------
A runtime exception occurs when there is a problem during the execution of the ``compute()`` function, 
after the initial checks for input validity have passed. When this happens, the module must raise a ``NodeRuntimeException``.

A runtime exception is not considered as critical as ``NodeInputException``, since the error can be caused by the content being analyzed rather than the developer's code. 
If the process is set up to run on multiple files (using a master node), only the current iteration will fail, and the process will continue with the next iteration. 
At the end of all iterations, the user will be informed that an error occurred during one or more iterations.

Here are a few examples where your module should raise a ``NodeRuntimeException``:

- A file you are trying to open is locked by another software and cannot be accessed.
- The file you are trying to read is empty or improperly formatted.
- There isn't enough disk space to save a file.
- You lack the necessary credentials to perform an action on the file system.

It is important that the developer catches these errors to help the user understand why Snooz failed to analyze their data.

Here's an example of how to handle a runtime error in a ``compute()`` function:

.. code-block:: python

   try : 
         dataframe.to_csv(path_or_buf=filename, sep='\t', \
            index=False, index_label='False', mode='a', header=write_header, encoding="utf_8")
   except PermissionError :
         raise NodeRuntimeException(self.identifier, "SpindlesDetails",
            f"Snooz can not write in the file {filename}.",
            hint="Close the file if it is open in another program (Excel), check that the folder "
                 "can be written, then run the tool again.")


The ``NodeRuntimeException`` class definition is :

.. code-block:: python

   from commons.NodeException import NodeException
   class NodeRuntimeException(NodeException):
      def __init__(self, node_identifier, param_name, message, hint=None):
         super().__init__(node_identifier, param_name, message, hint)
         self.message = message

Parameter Definition :

- **node_identifier**: Indicates which instance of a module is responsible for generating the exception, this is useful when you have multiple instances of the same module inside a process.
- **param_name**: The label of the input parameter.
- **message**: The string to be displayed in the log for the user.
- **hint** (optional): What the user can do, shown as "What to do" (see :ref:`module_error_hint`).

.. _module_error_hint:

What to do (hint)
---------------------
The **hint** of an exception is the "What to do" of the error, written by the author of the module next to its message. Snooz shows it after the message in the window at the end of the run, in the log and in the file list of the run.

- Give a hint to each error that a user can meet, where its cause is known.
- When you edit a module, give the hints of its errors in the same change, and raise the version of the module as usual. Every module gets its hints over time.
- The hint says what the user does (the step, the tool or the file to check, the program to close) in one or two short sentences. It does not repeat the message. Names from the interface are in quotation marks, as on the pages.
- No hint when the cause is not known, and none for the checks a user cannot meet (an input of the wrong type, a setting the page already checks). Snooz then gives a general hint when the message matches a common problem (a file open in another program, a missing file), or none.
- The argument **hint** exists in the versions of Snooz after 1.1.0. With an older Snooz, a module that uses it stops with a Python error. A package that uses it needs one of these versions.

.. code-block:: python

   raise NodeRuntimeException(self.identifier, "files",
      f"PSGReader file not found:{filename}",
      hint="Check that the file was not moved, renamed or deleted after it was added to the tool, "
           "and that its drive is connected.")

The same rule is in ``ui_design_guideline.md`` of the CEAMS package and of the package template, read by anyone who edits a module and by their AI agent.

.. note::

   Exceptions are logged automatically by Snooz. The **message** of the exception is shown to the user as the reason why the file stopped, in the window at the end of the run and in the log. Write it for the user. What to do goes in the **hint**.
   A message written with ``self._log_manager.log`` that starts with "WARNING" or "ERROR" is shown as a warning or an error in the log.
   You can view the logs by double-clicking on a module and checking the **Logs** tab,
   or by accessing the log of the last run from the Snooz menu: **Help -> Logs**. The log of each run is also saved as a text file in the Snooz log folder, ``Documents/Snooz/logs`` by default (**Help -> Log Folder**; another folder can be chosen in **File -> Settings**).

How to run a process over multiple files
====================================================================
TODO

More information about the modules
====================================================================
See :ref:`info_modules`.

More information about the tools
====================================================================
See :ref:`info_tools`.

More information about the packages
====================================================================
See :ref:`info_packages`.
.. _Visualize_EEG_Spectral_Power:

=================================================
Visualize EEG Spectral Power
=================================================

What it does and what you get
-----------------------------

This tool allows to generate images of spectral power of EEG signals, channels, and regions of interest (ROIs).
Besides, the user can generate images based on the preferred sleep stages, hour, cycle, and the total duration of the sleep.

The tool gives, in the output folder, pictures (.pdf files) of the EEG spectral power (see `Results`_)

* at the group level, one picture per group and one picture per channel or ROI per group;
* at the cohort level, one picture per cohort and one picture per channel or ROI.

Before you start
----------------

The tool reads the EEG spectral power report file (.tsv) generated from the :ref:`Power_Spectral_Analysis` tool, with one row per recording, channel and frequency bin. The section to display must be in the reports: check the distributions you need in the step "Output Files" of the :ref:`Power_Spectral_Analysis` tool.

.. NOTE::

     To modify the channel names displayed on the plot, we recommend first using the ":ref:`PSA_Cohort_Review`" tool.
     Customize the names in the generated report, then use that report in this tool for visualization purposes.

.. _Visualize_EEG_Spectral_Power_run:

Run it step by step
-------------------

The example draws the report ``E:/NSRR/psa_cohort.tsv`` written by :ref:`Power_Spectral_Analysis` for the channels ``EEG`` and ``EEG(sec)`` of the two NSRR recordings ``learn-nsrr01.edf`` and ``learn-nsrr02.edf`` (see :ref:`Power_Spectral_Analysis_run`), in N2 and N3, for the whole recording ("Total").

**1. "Input Files"**

- Add your EEG spectral power report file (.tsv), which is generated from the :ref:`Power_Spectral_Analysis` tool, with "Add reports".
- Select the channels in "Channels of the subject" or "Channels of the cohort". The channel labels cannot be edited in this tool.
- ROIs

  - Add ROIs ("Add ROI") and select them.
  - You can create ROIs to group channels with similar labels (e.g., C3-A2, C3-M2, C3) together.
  - You can choose to analyze either channels or ROIs, or both.
  - Check "blank" to leave the ROI empty when data are missing for the mean, otherwise the missing data are ignored. The ROI is named ``ROI_`` followed by its channel labels, with ``_b`` at the end when "blank" is checked.

In the example, add ``E:/NSRR/psa_cohort.tsv`` and keep the two channels.

.. image:: ./Visualize_EEG_Spectral_Power/psai_input_files.png
   :width: 600
   :alt: The step Input Files with the subjects learn-nsrr01 and learn-nsrr02 and the channels EEG and EEG(sec) checked
   :align: center

**2. "Group Definition"**

- Assign a group to each report file. Any group label is accepted. Check the report files in "Report files and their group", type the group in "Group label", then click "Apply to the selected files". You can also double-click a group to edit it.
- The number of groups is unlimited.
- At the cohort level, the report files with the same group label are put together.

.. warning::

   If you need to analyze subjects from a single report in two distinct groups, please create two separate report files—one for each group.

In the example, the report is in the group ``NSRR``.

.. image:: ./Visualize_EEG_Spectral_Power/psai_groups.png
   :width: 600
   :alt: The step Group Definition with the report psa_cohort.tsv in the group NSRR
   :align: center

**3. "Output Files"**

- Define the parameters for generating the images in "Pictures to generate". Images can be generated at either the **group level** ("Group level") or the **cohort level** ("Cohort level").

  - Group Level, to generate images for each individual group, "One picture per group" or "One picture per channel or ROI per group".
  - Cohort Level, to generate pictures for the cohort, "One picture per cohort" or "One picture per channel or ROI".

- In "Sleep stage selection", select the preferred sleep stages, and in "Section to display", the section to display ("Total", a sleep cycle, a clock hour or a stage hour, with "Desired cycle" or "Desired hour"). "All" plots the power of all the stages together. Some reports are computed on annotations instead of sleep stages (step "Section Selection" of the :ref:`Power_Spectral_Analysis` tool). For these reports, the annotations are plotted in place of the sleep stages, and the sleep stage selection is not used. A run cannot mix reports computed per sleep stage and reports computed on annotations.
- Specify desired display options in "Display options", such as plotting the mean and standard deviation EEG signal spectral power curve ("All the curves", "MEAN" or "MEAN + STD", the default), the logarithmic scales ("Logarithmic scale for the Y axis", checked by default, and "Logarithmic scale for the X axis"), "Show legend", setting axis limits ("Force axis limits"), the "Font", the "Font size" and the "Figure size (inch)".
- In the optional settings "Colors", define the first four colors of the pictures (see `Settings and algorithm details`_).
- Select the output folder to save the images in "Output folder" (click "Choose"). The pictures are .pdf files, and existing pictures with the same names are replaced.
- Click "Run".

In the example, choose "Group level" with its two pictures, check "N2" and "N3" only, keep "Total" and "MEAN + STD", and choose the folder ``E:/NSRR/psa_pics``.

.. image:: ./Visualize_EEG_Spectral_Power/psai_output.png
   :width: 600
   :alt: The step Output Files with the group level and its two pictures, N2 and N3 checked, Total, MEAN + STD and the folder E:/NSRR/psa_pics
   :align: center

Results
-------

In the example, the run took a few seconds. It wrote, in ``E:/NSRR/psa_pics``, ``psa_cohort_avg_psa_Total_N2+N3_mean_std.pdf`` (one picture per group), ``psa_cohort_EEG_psa_Total_N2+N3_mean_std.pdf`` and ``psa_cohort_EEG(sec)_psa_Total_N2+N3_mean_std.pdf`` (one picture per channel per group). The other pictures below were drawn by runs with "All the curves" and at the cohort level.

**Picture names**

At the group level, a picture is named with the report file name, the channel or ROI label, the section and the stages, then ``_mean`` or ``_mean_std`` (for example ``learn-nsrr01_PSA_report_EEG_psa_Total_All_mean_std.pdf``); "One picture per group" adds ``avg``. With "All the curves", nothing is added after the stages. The stages are joined by ``+`` (``N2+N3``). At the cohort level, a picture is named ``cohort_psa``, then the display option and the section, and the channel or ROI label for one picture per channel (for example ``cohort_psa_mean_std_Total_EEG.pdf``).

**Group Level**

- One picture per group

  All the selected channels or ROIs are illustrated on the same picture.

  Example of displaying all of the selected channels

  .. image:: ./Visualize_EEG_Spectral_Power/psa_cohort_avg_psa_Total_N2_N3.png
     :width: 500
     :alt: One picture per group, the mean spectral power of the channels EEG and EEG(sec) in N2 and N3 for the NSRR report

  Example of displaying mean and standard deviation of the selected channels

  .. image:: ./Visualize_EEG_Spectral_Power/psa_cohort_avg_psa_Total_N2_N3_mean_std.png
     :width: 500
     :alt: One picture per group, the mean and standard deviation of the spectral power of the channels EEG and EEG(sec) in N2 and N3

- One picture per channel or ROI per group

  All the subjects in a group are illustrated on the same picture.

  Example of displaying all of the subjects for a specific channel

  .. image:: ./Visualize_EEG_Spectral_Power/psa_cohort_EEG_psa_Total_N2_N3.png
     :width: 500
     :alt: One picture per channel, the spectral power of learn-nsrr01 and learn-nsrr02 for the channel EEG in N2 and N3

  Example of displaying mean and standard deviation of the subjects for a specific channel

  .. image:: ./Visualize_EEG_Spectral_Power/psa_cohort_EEG_psa_Total_N2_N3_mean_std.png
     :width: 500
     :alt: One picture per channel, the mean and standard deviation of the spectral power of the subjects for the channel EEG in N2 and N3

**Cohort Level**

- One picture per cohort

  PSA averaged across channels per group of subjects.
  Each PSA curve represents the signal averaged across all the selected channels or ROIs for a group of subjects.

  Example of displaying all of the subjects in a cohort

  .. image:: ./Visualize_EEG_Spectral_Power/cohort_psa_all_Total.png
     :width: 500
     :alt: One picture per cohort, the spectral power of each subject of the group NSRR averaged across the channels, in N2 and N3

  Example of displaying mean and standard deviation of the subjects in a cohort

  .. image:: ./Visualize_EEG_Spectral_Power/cohort_psa_mean_std_Total.png
     :width: 500
     :alt: One picture per cohort, the mean and standard deviation of the spectral power of the group NSRR, in N2 and N3

- One picture per channel or ROI

  PSA per channel per group of subjects.
  Each PSA curve represents the signal for a selected channel or ROI for a group of subjects.

  Example of displaying all of the subjects for a specific channel in a cohort

  .. image:: ./Visualize_EEG_Spectral_Power/cohort_psa_all_Total_EEG.png
     :width: 500
     :alt: One picture per channel at the cohort level, the spectral power of each subject of the group NSRR for the channel EEG

  Example of displaying mean and standard deviation of the subjects for a specific channel in a cohort

  .. image:: ./Visualize_EEG_Spectral_Power/cohort_psa_mean_std_Total_EEG.png
     :width: 500
     :alt: One picture per channel at the cohort level, the mean and standard deviation of the spectral power of the group NSRR for the channel EEG

Troubleshooting
---------------

**"Make sure to select at the least one output in the step '3-Output Files'."**

Check at least one picture in "Pictures to generate".

**"Make sure to set the output folder in the step '3-Output Files'."**

Choose the folder in "Output folder" before clicking "Run".

**A section or a stage is missing on the pictures**

The section must be in the reports. Check the distributions you need in the step "Output Files" of the :ref:`Power_Spectral_Analysis` tool.

**The run stops with reports per sleep stage and per annotation**

A run cannot mix reports computed per sleep stage and reports computed on annotations. Run the tool once for each kind of report.

**The run stopped**

The window at the end of the run gives the reason and what to do. See :ref:`run_log`.

Settings and algorithm details
------------------------------

**Colors**

In the optional settings "Colors", define the first four colors of the pictures (ten colors are available), for "Pictures at the group level" ("Channel #1" to "Channel #4" for one picture per group, "Group #1" to "Group #4" for one picture per channel) and "Pictures at the cohort level" ("Group #1" to "Group #4"). With "Auto", the colors are blue, red, green, purple, orange, brown, pink, gray, olive and cyan. On every picture, the sleep stages are differentiated by the line style.

**The modules**

The process of the tool reads the reports and draws the pictures with :ref:`module_psapicsgenerator`.

References
----------

The tool has no reference.

Version history
---------------

* v2.0.0 : Distributed with CEAMS package version 7.3.0 — Snooz beta 3.0.0
	- Initial release of the tool.

* v2.0.1 : Distributed with CEAMS package version 7.4.0 — Snooz 1.0.0
	- The title of the figures has been removed to allow more flexibility for the users.
	- Some parameter names have been changed internally to be clearer for developers, leading to an increase in the tool's version number.

* v2.2.0 : Distributed with CEAMS package version 7.5.0 — Snooz Toolbox 1.1.0
	- Added separate logarithmic scale options for the X axis (frequency) and the Y axis (power) in the Output Files step.
	- Added support for the per-annotation reports of the Power Spectral Analysis tool: the annotations are drawn in place of the sleep stages (sleep-stage and annotation reports cannot be mixed in one run).
	- Updated the forms to the new look of Snooz Toolbox 1.1.0 (Inter font, light and dark themes).
	- Improved plotting range, stage selection, font choices, and PDF export safety

* v2.2.2 : Distributed with CEAMS package version 7.6.0 — Snooz Toolbox 1.2.0
	- Redesigned the pages and the step descriptions of the tool.
	- Corrected the Output Files page: the pictures are named with the report file name (not the PSG recording).
	- The button “Read more!” at the bottom of the page is now named “Tool documentation”, and the texts of the tool use this name.

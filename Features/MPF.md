# MPF

**MPF** is the main GUI component of the Media Preservation Frontend (MPF) project. This confusing naming exists because originally, MPF (the project) contained only a single component: MPF (the GUI application). Since then, most of the specialzied logic has been abstracted into `MPF.Library`, a shared DLL that contains parsing, scanning, and submission generation logic. Both MPF the project and application used to be called **DICUI** since they were just wrappers for DiscImageCreator initially.

**PLEASE NOTE:** Many parts of this page are now out of date due to changes in both the structure of the internal code and changes to the UI. Please use these only as general guidelines until screenshots and other information can be updated.

## Main Window

[[mpf_main_with_log.png|Main Window - Log Expanded]]

_Main window with log expanded_

[[mpf_main_no_log.png|Main Window - Log Collapsed]]

_Main window with log collapsed_

The main window allows the user to do almost everything they need to when it comes to running an individual dump. Some of the major highlights include:

- Selecting a System and Media type to automatically load a dumping profile
- Set the output name and location (automatically set by a combination of media label, settings, and media type)
- Select the drive to dump
- Set the drive speed for dumping (where applicable)
- Start and stop dumping
- Scan for new drives and media
- Scan for copy protection without needing a dump
- Setting custom parameters to send to the base dumping program

The log panel is an optional (but recommended) section of the main window that shows the current status and history of program outputs. This is useful in seeing how or why a dump failed as well as any other pieces of information that may be good to track for submitting issues. Please note that this does not include outputs from dumping programs by default.

Setting custom parameters have some quirks that need to be addressed:

- In order to set custom parameters, the checkbox next to the parameter list needs to be toggled. Once you're done, it's recommended to toggle the checkbox again to ensure your changes are reflected back to the UI. Otherwise, if you start dumping, it will prompt you to make sure your edits are what you want to run instead of the settings in the UI.
- Setting custom parameters overrides anything that is put into the UI. Even if it's not immediately reflected (such as path or system), it will still override anything set there. Keep that in mind if you set both custom parameters and other options in the UI. The recommendation is to do all UI options first, then do custom parameters, if applicable.
- Custom parameters are validated before attempting to run. This means that each wrapper implementation contains a full list of valid flags and combinations. This can lead to some issues if the base program has updated but MPF has not. Use that at your own risk.

## Options Window

The options window contains all of the settings that can also be configured in the `MPF.exe.config` file. **It is highly recommended to look at the options window, especially if you are migrating from an older version of DICUI!**

### Paths Tab

[[mpf_options_path_tab.png|Options Window - Path Tab]]

The Paths tab contains settings for the paths to the supported tools, the ability to select which tool is used during dumping, and the default output directory.

### Dumping Tab

[[mpf_options_dumping_tab.png|Options Window - Dumping Tab]]

The Dumping tab contains all of the options that generically apply to all dumping programs. This includes pre- and post-dump steps, default speed values for the three major types of optical media, and options to change how the dumping process behaves.

### Aaru and DiscImageCreator Tabs

[[mpf_options_aaru_tab.png|Options Window - Aaru Tab]]

_Aaru tab_

[[mpf_options_dic_tab.png|Options Window - DiscImageCreator Tab]]

_DiscImageCreator tab_

These tabs contain settings unique to each of those applications, such as reread counts and special flags for different dumping styles.

### Logging Tab

[[mpf_options_logging_tab.png|Options Window - Logging Tab]]

The Logging tab contains options pertaining to output to the log panel, including processing of dumping program outputs.

### Login Tab

[[mpf_options_login_tab.png|Options Window - Login Tab]]

The Login tab currently only contains the ability to add login information for Redump. This may change in the future.

## Disc Information Window

Once a piece of media has finished dumping, and the user has the option enabled, a disc information window will pop up to allow for easy entry of many of the most common metadata fields.

### Common Info Tab

[[mpf_info_common_tab.png|Disc Information Window - Common Info Tab]]

The Common Info tab houses all of the information that is not specific to a single type of media. This includes things like the title of the software, category, region of release, languages supported, and other notes.

### Ringcode Tabs

[[mpf_info_data_l0_tab.png|Disc Information Window - Data Side Tab]]

For all supported optical media types, there will be at least two of these tabs present for inputting relevant ringcode information. For media with 2 or more layers in the data, the tabs will update accordingly.

For more information about ringcodes, please see the **Ring Code Guide** button at the bottom of the window or the [Ring Code Guide|http://wiki.redump.org/index.php?title=Ring_Code_Guide) on the Redump wiki.

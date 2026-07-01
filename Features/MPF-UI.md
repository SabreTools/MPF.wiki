# MPF UI

**MPF UI** is the main GUI component of the Media Preservation Frontend (MPF) project. This confusing naming exists because originally, MPF (the project) contained only a single component: MPF (the GUI application). Since then, most of the specialized logic has been abstracted into separate libraries that deal with parsing, scanning, and submission generation logic. Both MPF the project, and MPF the application, used to be called **DICUI** since they were initially just wrappers for [DiscImageCreator](https://github.com/saramibreak/DiscImageCreator).

**Note**: These screenshots are old and the UI may have changed in some places.

## Main Window

![main_window_log_expanded](https://github.com/SabreTools/MPF/assets/138427222/7d8b1e9f-2852-4308-998c-4e2a869299b9)

_Main window with log expanded_

![main_window_log_collapsed](https://github.com/SabreTools/MPF/assets/138427222/c58ee238-959a-4847-b613-fc61eb141825)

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

The options window contains all of the settings that can also be configured in the `config.json` file. **It is highly recommended to look at the options window, especially if you are migrating from an older version of MPF!**

### General Tab

![options_general](https://github.com/SabreTools/MPF/assets/138427222/95002e00-2458-4ef1-b696-7e21a86c2b8d)

The General tab contains options to do with MPF as a program, as well as automatic detection and logging.

### Paths Tab

![options_paths](https://github.com/SabreTools/MPF/assets/138427222/92a5ddcd-654c-41f4-b9fd-8c88ba96c129)

The Paths tab contains settings for the paths to the supported tools, the ability to select which tool is used during dumping, and the default output directory.

### Dumping Tab

![options_dumping](https://github.com/SabreTools/MPF/assets/138427222/f3d65b3c-339e-4408-901b-eae7f5387038)

The Dumping tab contains all of the options that generically apply to all dumping programs. This includes pre- and post-dump steps, default speed values for the three major types of optical media, and options to change how the dumping process behaves.

### Programs Tab

![options_programs](https://github.com/SabreTools/MPF/assets/138427222/77692554-4f0d-41ce-8cf8-28f0e3ab1fbb)

The Programs tab contains all the dumping program-specific settings. These may be changed on a per-dump basis using the Custom Parameters box.

### Login Info Tab

![options_login](https://github.com/SabreTools/MPF/assets/138427222/81a4c397-2649-4923-b845-9507cc330bb4)

The Login tab currently only contains the ability to add login information for Redump. This allows MPF to check your hashes against the redump.info database, and pull relevant information to help fill out your submission info for you.

## Disc Information Window

Once a piece of media has finished dumping, and the user has the option enabled, a disc information window will pop up to allow for easy entry of many of the most common metadata fields.

### Common Info Tab

![di_common](https://github.com/SabreTools/MPF/assets/138427222/5823e440-2258-42ee-8470-046e85762b37)

The Common Info tab houses all of the information that is not specific to a single type of media. This includes things like the title of the software, category, region of release, languages supported, and other notes.

### Additional Info Tab

![di_additional](https://github.com/SabreTools/MPF/assets/138427222/5b6ae8e7-18b5-4733-bb91-ec95fd81733c)

The Additional Info Tab contains extra metadata that are not specific to a single type of media. This includes things like the comments, protection, and other serial numbers.

### Contents Tab

![di_contents](https://github.com/SabreTools/MPF/assets/138427222/7c053c84-341f-4ee5-a123-5ea70f0de305)

The Contents Tab contains information regarding different types of content present on the media, such as games, demos, and videos.

### Ringcodes Tab

![di_ringcodes](https://github.com/SabreTools/MPF/assets/138427222/74125fc1-de12-407b-b597-2fba3de41169)

For all supported optical media types, there will be a section for information regarding each layer and type of ringcodes.

For more information about ringcodes, please see the **Ring Code Guide** button at the bottom of the window or the [Ring Code Guide](https://wiki.redump.info/index.php?title=Ring_Code_Guide) on the Redump wiki.

### Read-Only Info Tab

![di_readonly](https://github.com/SabreTools/MPF/assets/138427222/c7acbdab-1e06-4492-9607-9fbefdaff008)

The Read-Only Tab contains information that MPF has obtained from the dump and will be included in the submission, but cannot be edited by the user, such as Header and PVD information. If Login information is provided in the settings, matching redump.info disc IDs will also be provided.

# Components of the MPF Project

The MPF project contains two actual programs: **MPF** and **MPF Check**. Both output the same, standardized `submissionInfo` format based on Redump submission criteria. Below is a brief comparison of both:

| Program Name | Interface | OS Compatibility | Can Dump Directly | Notes |
|--------------|-----------|------------------|-------------------|-------|
| [MPF](https://github.com/SabreTools/MPF/wiki/MPF) | GUI | [.NET 6](https://github.com/dotnet/core/blob/main/release-notes/6.0/supported-os.md) and [.NET 7](https://github.com/dotnet/core/blob/main/release-notes/7.0/supported-os.md) | Yes | Includes tailored profiles that can be selected from the main window for easier dumping with supported programs. It is able to access the disc post-dump to gather more information automatically, including versions and copy protection status. Configuration is done either using the Options window within the GUI or directly in the configuration file. |
| [MPF Check](https://github.com/SabreTools/MPF/wiki/MPF-Check) | Commandline | [.NET 6](https://github.com/dotnet/core/blob/main/release-notes/6.0/supported-os.md) and [.NET 7](https://github.com/dotnet/core/blob/main/release-notes/7.0/supported-os.md) | No | Meant as a wrapper around the post-dump steps of MPF to be run on pre-existing dumps. It does not attempt to access original media to gather more information, so only data derived from the output files is included. Configuration is purely done by per-run parameters. |

Please see the individual pages for more details on each program.

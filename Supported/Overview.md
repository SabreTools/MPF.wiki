# Dumping Program Overview

DICUI used to only be a frontend for DiscImageCreator (hence the name) but multiple dumpers and parsed outputs are now available. To make it easier on users, below is a table representing the various dumping programs and their relevant features.

| Program Name | Short Name | Can Dump | Can Check | Redump Compatible Output |
|--------------|------------|----------|-----------|--------------------------|
| [Aaru](https://github.com/SabreTools/DICUI/wiki/Aaru) | `aaru` | Yes | Yes | Partial |
| [CleanRip](https://github.com/SabreTools/DICUI/wiki/CleanRip) | `cleanrip` | No | Yes | Partial |
| [DCDumper](https://github.com/SabreTools/DICUI/wiki/DCDumper) | `dcd` | No | No | Yes |
| [dd for Windows](https://github.com/SabreTools/DICUI/wiki/dd) | `dd` | Yes | No | No |
| [DiscImageCreator](https://github.com/SabreTools/DICUI/wiki/DiscImageCreator) | `dic` | Yes | Yes | Yes |
| [UmdImageCreator](https://github.com/SabreTools/DICUI/wiki/UmdImageCreator) | `uic` | No | Yes | Yes |

For users who are concerned about having exact matches to submit or verify against Redump, **DiscImageCreator** is essentially your only option. None of the other supported dumping tools can produce the full array of outputs that are used by Redump submissions. This is considered the standard for the Redump project which will likely not change anytime soon.

**Aaru** is, in the long term, a much better solution for dumping given the amount of disc metadata is included in the default AIF output and associated dumping files. Things like hashes will likely match for verification's sake, but the output AIF files, due to their unique format, will not be an external match. However, AIF outputs can be converted to BIN/CUE using Aaru, though not in the split format used by Redump.

**Note:** In general, WIP builds for all above programs are not supported with new flags or features until they make it into the stable release. Sometimes branches will be created for larger upcoming updates to make the transition easier.
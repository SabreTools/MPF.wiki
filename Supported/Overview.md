# Dumping Program Overview

MPF used to only be a frontend for DiscImageCreator but multiple dumpers and parsed outputs are now available. To make it easier on users, below is a table representing the various dumping programs and their relevant features.

| Program Name | Short Name | Can Dump | Can Check | Redump Compatible Output |
|--------------|------------|----------|-----------|--------------------------|
| [Aaru](https://github.com/SabreTools/MPF/wiki/Aaru) | `aaru` | Yes | Yes | Partial |
| [CleanRip](https://github.com/SabreTools/MPF/wiki/CleanRip) | `cleanrip` | No | Yes | Partial |
| [DCDumper](https://github.com/SabreTools/MPF/wiki/DCDumper) | `dcd` | No | No | Yes |
| [DiscImageCreator](https://github.com/SabreTools/MPF/wiki/DiscImageCreator) | `dic` | Yes | Yes | Yes |
| [Redumper](https://github.com/SabreTools/MPF/wiki/Redumper) | `rd` | Yes | Yes | Yes |
| [UmdImageCreator](https://github.com/SabreTools/MPF/wiki/UmdImageCreator) | `uic` | No | Yes | Yes |

For users who are concerned about having exact matches to submit or verify against Redump, **DiscImageCreator** is currently the default option. None of the other supported dumping tools can produce the full array of outputs that are used by Redump submissions. This is considered the standard for the Redump project which will likely not change anytime soon.

**Aaru** is, in the long term, a much better solution for dumping given the amount of disc metadata is included in the default Aaruformat output and associated dumping files. Things like hashes will likely match for verification's sake, but the output Aaruformat files, due to their unique format, will not be an external match. However, Aaruformat outputs can be converted to BIN/CUE using Aaru, though not in the split format used by Redump.

**Note:** In general, WIP builds for all above programs are not supported with new flags or features until they make it into the stable release. Sometimes branches will be created for larger upcoming updates to make the transition easier.

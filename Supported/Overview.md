# Dumping Program Overview

MPF used to only be a frontend for DiscImageCreator but multiple dumpers and parsed outputs are now available. To make it easier on users, below is a table representing the various dumping programs and their relevant features.

| Program Name | Short Name | Can Dump | Can Check | Redump Compatible Output |
| --- | --- | --- | --- | --- |
| [Aaru](https://github.com/SabreTools/MPF/wiki/Aaru) | `aaru` | Yes | Yes | Partial |
| [CleanRip](https://github.com/SabreTools/MPF/wiki/CleanRip) | `cleanrip` | No | Yes | Partial |
| [DiscImageCreator](https://github.com/SabreTools/MPF/wiki/DiscImageCreator) | `dic` | Yes | Yes | Yes |
| [dreamdump](https://github.com/SabreTools/MPF/wiki/dreamdump) | `dreamdump` | No | No | Yes |
| PS3 CFW with [GetKey](https://archive.org/download/GetKeyR2GameOS.7z/GetKey-r2-GameOS.7z) | `ps3cfw` | No | Yes | Yes |
| [Redumper](https://github.com/SabreTools/MPF/wiki/Redumper) | `redumper` | Yes | Yes | Yes |
| [UmdImageCreator](https://github.com/SabreTools/MPF/wiki/UmdImageCreator) | `uic` | No | Yes | Yes |
| [XboxBackupCreator](https://archive.org/download/xbox-tools/Xbox_Backup_Creator-v2.9.0.425.zip) | `xbc` | No | Yes | Yes |

For users who are concerned about having exact matches to submit or verify against Redump, **Redumper** is currently the default option. Along with *DiscImageCreator*, it is considered the standard for the Redump project.

**Aaru** is, in the long term, a much better solution for dumping given the amount of disc metadata is included in the default Aaruformat output and associated dumping files. Things like hashes will likely match for verification's sake, but the output Aaruformat files, due to their unique format, will not be an external match. However, Aaruformat outputs can be converted to BIN/CUE using Aaru, though not in the split format used by Redump.

**Note:** In general, WIP builds for all above programs are not supported with new flags or features until they make it into the stable release. Sometimes branches will be created for larger upcoming updates to make the transition easier.

## Supported Systems

There are a lot of systems that are technically supported for dumping and verification if only because a lot of media is similarly accessible. For convenience, the list of currently accepted systems below has been separated into categories. Each entry has the short name used for both **MPF.Check** and **MPF CLI** along with a brief description.

### Arcade

| Value | Description |
| ----- | ----------- |
| **NO SHORT NAME** | Amiga CUBO CD32 |
| **NO SHORT NAME** | American Laser Games 3DO |
| **NO SHORT NAME** | Atari 3DO |
| **NO SHORT NAME** | Atronic |
| **NO SHORT NAME** | AUSCOM System 1 |
| **NO SHORT NAME** | Bally Game Magic |
| **NO SHORT NAME** | Capcom CP System III |
| `fpp` | funworld PHOTO PLAY |
| **NO SHORT NAME** | FuRyu & Omron Purikura |
| **NO SHORT NAME** | Global VR PC-Based Systems |
| **NO SHORT NAME** | Global VR Vortek |
| **NO SHORT NAME** | Global VR Vortek V3 |
| **NO SHORT NAME** | ICE PC-based Hardware |
| `ite` | Incredible Technologies Eagle |
| **NO SHORT NAME** | Incredible Technologies PC-Based Systems |
| **NO SHORT NAME** | JVL iTouch |
| `kea` | Konami e-Amusement |
| `kfb` | Konami FireBeat |
| `km2` | Konami M2 |
| **NO SHORT NAME** | Konami Python |
| **NO SHORT NAME** | Konami Python 2 |
| `ks573` | Konami System 573 |
| `ksgv` | Konami System GV |
| `kt` | Konami Twinkle |
| **NO SHORT NAME** | Konami PC-Based Systems |
| **NO SHORT NAME** | Merit Industries Boardwalk |
| **NO SHORT NAME** | Merit Industries MegaTouch Force |
| **NO SHORT NAME** | Merit Industries MegaTouch ION |
| **NO SHORT NAME** | Merit Industries MegaTouch Maxx |
| **NO SHORT NAME** | Merit Industries MegaTouch XL |
| **NO SHORT NAME** | Namco Purikura |
| `trf` | Namco / Sega / Nintendo Triforce |
| `ns12` | Namco System 12 |
| `ns246` | Namco System 246 / System 256 |
| **NO SHORT NAME** | New Jatre CD-i |
| **NO SHORT NAME** | Nichibutsu High Rate System |
| **NO SHORT NAME** | Nichibutsu Super CD |
| **NO SHORT NAME** | Nichibutsu X-Rate System |
| `m2` | Panasonic M2 |
| **NO SHORT NAME** | PhotoPlay PC-based Systems |
| **NO SHORT NAME** | Raw Thrills PC-Based Systems |
| **NO SHORT NAME** | Sega ALLS |
| `chihiro` | Sega Chihiro |
| **NO SHORT NAME** | Sega Europa-R |
| `lindbergh` | Sega Lindbergh |
| `naomi` | Sega Naomi |
| `naomi2` | Sega Naomi 2 |
| **NO SHORT NAME** | Sega NAOMI Satellite Terminal PC |
| **NO SHORT NAME** | Sega Nu |
| **NO SHORT NAME** | Sega Nu 1.1 |
| **NO SHORT NAME** | Sega Nu 2 |
| **NO SHORT NAME** | Sega Nu SX |
| `sre` | Sega RingEdge |
| `sre2` | Sega RingEdge 2 |
| **NO SHORT NAME** | Sega RingWide |
| **NO SHORT NAME** | Sega System 32 |
| `stv` | Sega Titan Video |
| **NO SHORT NAME** | Seibu CATS System |
| `quizard` | TAB-Austria Quizard |
| **NO SHORT NAME** | Tsunami TsuMo Multi Game Motion System |
| **NO SHORT NAME** | UltraCade PC-based Systems |

### Computers

| Value | Description |
| ----- | ----------- |
| `arch` | Acorn Archimedes CD |
| `mac` | Apple Macintosh |
| `acd` | Commodore Amiga CD |
| `fmt` | Fujitsu FM Towns series |
| `pc` | IBM PC-Compatibles |
| `pc-88` | NEC PC-88 series |
| `pc-98` | NEC PC-98 series |
| `x68k` | Sharp X68000 |

### Consoles

| Value | Description |
| ----- | ----------- |
| `ajcd` | Atari Jaguar CD Interactive Multimedia System |
| `playdia` | Bandai Playdia Quick Interactive System |
| `pippin` | Apple-Bandai Pippin ATMARK and @WORLD |
| `cd32` | Commodore Amiga CD32 |
| `cdtv` | Commodore CDTV |
| **NO SHORT NAME** | Envizions EVO Smart Console |
| **NO SHORT NAME** | Fujitsu FM Towns Marty |
| **NO SHORT NAME** | Hasbro iON Educational Gaming System |
| `hvn` | Hasbro VideoNow |
| `hvnc` | Hasbro VideoNow Color |
| `hvnjr` | Hasbro VideoNow Jr. |
| `hvnxp` | Hasbro VideoNow XP |
| `ixl` | Mattel / Fisher Price iXL Learning System |
| `hs` | Mattel HyperScan |
| `vis` | Tandy-Memorex Visual Information System |
| `xbox` | Microsoft Xbox |
| `xbox360` | Microsoft Xbox 360 |
| `xboxone` | Microsoft Xbox One |
| `xboxsx` | Microsoft Xbox Series X |
| `pce` | NEC PC-Engine CD / TurboGrafx CD |
| `pc-fx` | NEC PC-FX and PC-FXGA |
| `gc` | Ninendo GameCube |
| **NO SHORT NAME** | Nintendo-Sony Super NES CD-ROM System |
| `wii` | Nintendo Wii |
| `wiiu` | Nintendo Wii U |
| `3do` | Panasonic 3DO Interactive Multiplayer |
| `cdi` | Philips CD-i |
| **NO SHORT NAME** | Playmaji Polymega |
| **NO SHORT NAME** | Pioneer LaserActive |
| `dc` | Sega Dreamcast |
| `mcd` | Sega Mega-CD / Sega CD / Sega 32X CD |
| `ss` | Sega Saturn |
| `ngcd` | SNK Neo Geo CD |
| `psx` | Sony PlayStation |
| `ps2` | Sony PlayStation 2 |
| `ps3` | Sony PlayStation 3 |
| `ps4` | Sony PlayStation 4 |
| `ps5` | Sony PlayStation 5 |
| `psp` | Sony PlayStation Portable |
| `nuon` | VM Labs Nuon |
| `vflash` | VTech V.Flash and V.Smile Pro |
| `gamewave` | ZAPiT Games GameWave Family Entertainment System |

### Other

| Value | Description |
| ----- | ----------- |
| `audio-cd` | Audio CD |
| `bd-video` | Blu-Ray Video |
| **NO SHORT NAME** | DVD-Audio |
| `dvd-video` | DVD-Video |
| `enhanced-cd` | Enhanced CD |
| `hddvd-video` | HD DVD-Video |
| `navi21` | Navisoft Naviken 2.1 |
| `palm` | Palm OS |
| `photo-cd` | Photo-CD |
| `psxgs` | PlayStation GameShark Update discs |
| `ppc` | Pocket PC |
| **NO SHORT NAME** | Psion |
| **NO SHORT NAME** | Rainbow Disc |
| `sp21` | Sega Prologue 21 Multimedia Karaoke System |
| **NO SHORT NAME** | Sharp Zaurus |
| **NO SHORT NAME** | Sony Electronic Book |
| **NO SHORT NAME** | Super Audio CD |
| `iktv` | Tao iKTV |
| `ksite` | Tomy Kiss-Site |
| `vcd` | Video CD |

## Supported Media Types

Below is a list of currently dumpable or verifiable media types along with a brief description:

| Value | Description |
| ----- | ----------- |
| `bd, bdrom` | Blu-Ray and variants |
| `cd, cdrom` | Compact Disc and variants |
| `dvd, dvdrom` | Digital Versatile Disc and variants |
| `fd, floppy` | Floppy disk and diskette |
| `gd, gdrom` | Gigabyte Disc |
| `hddvd` | High Definition Digital Versatile Disc |
| `hdd` | Hard disk drive and variants |
| `gc, gamecube` | GameCube Game Disc (Mini-DVD based) |
| `umd` | Universal Media Disc |
| `wii` | Wii Optical Disc (DVD based) |
| `wiiu` | WiiU Optical Disc (BD based) |

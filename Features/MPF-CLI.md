# MPF CLI

**MPF Check** is an optional commandline component in the MPF project. This came about as a response to a lack of UI support on the Linux side. The goal of this program is to provide a way to invoke dumping programs in a similar way to the UI but on all supported platforms.

## Usage

`MPF.CLI <standalone>`

OR

`MPF.CLI <system> [options]`

## Standalone Options

| Flags | Short Description | Long Description |
| ----- | ----------------- | ---------------- |
| `h, ?, help` | Show help | Displays a help text to show possible options and parameters. |
| `version` | Print version | Prints the current program version and quits |
| `lc, listcodes` | List supported comment/content site codes | Shows a list of all Redump.org site codes, along with an indicator as to whether they go in the Comments field or the Contents field |
| `lo, listconfig` | List current configuration values |
| `lm, listmedia` | List media types | Shows a list of *all* possible media types, including ones that are currently unsupported |
| `ls, listsystems` | List systems | Shows a list of *all* possible systems, including the ones that are currently unsupported |
| `lp, listprograms` | List programs | Shows a list of currently supported dumping and verification programs |
| `i, interactive` | Enable interactive mode | Enters a minimal interactive mode to provide a TUI-like interface for users who want it. |

## Site Codes

A list of all site codes is maintained at the [Redump Wiki](http://wiki.redump.org/index.php?title=Special_Site_Codes) and will not be mirrored here.

## System Types

There are a lot of systems that are technically supported for dumping and verification if only because a lot of media is similarly accessible. For convenience, the list of currently accepted systems below has been separated into categories. Each entry has the short name used for **MPF CLI** along with a brief description.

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
| **NO SHORT NAME** | Konami / Bemani Python |
| **NO SHORT NAME** | Konami / Bemani Python 2 |
| `ks573` | Konami System 573 |
| `ksgv` | Konami System GV |
| `kt` | Konami Twinkle |
| **NO SHORT NAME** | Konami PC-Based Systems |
| **NO SHORT NAME** | Merit Industries Boardwalk |
| **NO SHORT NAME** | Merit Industries MegaTouch Force |
| **NO SHORT NAME** | Merit Industries MegaTouch ION |
| **NO SHORT NAME** | Merit Industries MegaTouch Maxx |
| **NO SHORT NAME** | Merit Industries MegaTouch XL |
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
| **NO SHORT NAME** | Sega Nu |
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
| `cdi` | Philips Compact Disc-Interactive |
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
| **NO SHORT NAME** | Rainbow Disc |
| `sp21` | Sega Prologue 21 Multimedia Karaoke System |
| **NO SHORT NAME** | Sony Electronic Book |
| **NO SHORT NAME** | Super Audio CD |
| `iktv` | Tao iKTV |
| `ksite` | Tomy Kiss-Site |
| `vcd` | Video CD |

## Options

Unlike [MPF Check](https://github.com/SabreTools/MPF/wiki/MPF-Check), **MPF CLI** uses the same configuration file that [MPF UI](https://github.com/SabreTools/MPF/wiki/MPF-UI) does. A blank version of this configuration file will be generated on first run.

| Flags | Short Description | Long Description |
| ----- | ----------------- | ---------------- |
| `-u <program>`<br/>`--use <program>` | Override default dumping program | Instead of using the dumping program defined in the configuration file, set a different program for this run. See [Overview](https://github.com/SabreTools/MPF/wiki/Overview) for more details about supported programs. |
| `-t <type>`<br/>`--mediatype <type>` | Set media type for dumping | **REQUIRED for DiscImageCreator only.** Explicitly set the media type for dumping. For most programs, this only affects default parameters and dumping speed. See below for accepted values. |
| `-d <devicepath>`<br/>`--device <devicepath>` | Physical drive path | **REQUIRED if no custom parameters are set.** Set the physical device path to use for dumping. e.g. `D:\` or `/dev/sg0` |
| `-m <dirpath>`<br/>`--mounted <dirpath>` | Mounted filesystem path for additional checks | Set a separate path to be used for filesystem checks, such as copy protection scanning. |
| `-f "<filepath>"`<br/>`--file "<filepath>"` | Output file path | Set the output file path to be used during dumping, otherwise a default output path will be used. This file path should include both the directory and filename. e.g. `C:\ISO\track.bin` or `/opt/mpf/iso/track.bin`. |
| `-s <speed>`<br/>`--speed <speed>` | Override default dumping speed | Instead of using the default dumping speeds defined in the configuration file, set a different speed for this run. |
| `-c "<params>"`<br/>`--custom "<params>"` | Custom parameters to use | Instead of using the default parameters generated for the media type and system combination provided, use an alternative set of parameters instead. |

**WARNING:** Custom dumping parameters, if used, will fully replace the default parameters All dumping parameters need to be supplied if doing this. Otherwise, both a drive path and output file path are required.

**NOTE:** Mounted filesystem path is only recommended on OSes that require block device dumping, usually Linux and macOS.

### Media Types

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

## Examples

Dump an IBM PC-Compatible CD on Windows, using the configuration-defined dumping program.

    cd pc -d D:\ -f C:\ISO\track.bin

Dump a Sony PlayStation CD on Linux, overriding the configuration-defined dumping program to Redumper and setting the drive speed to 8.

    cd psx -u redumper -d /dev/sg0 -f /home/mpf/iso/track.bin -s 8

Dump a DVD-Video on Linux, overriding the configuration-defined dumping program to Aaru and setting a mounted path.

    dvd dvd-video -u aaru -d /dev/sg0 -m /mnt/dvd -f /home/mpf/iso/track.iso

Dump an IBM PC-Compatible DVD on Windows with fully custom parameters.

    dvd pc -c "dvd D track.iso 8 /rr 2000"

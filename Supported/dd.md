# dd for Windows

**Homepage:** [chrysocome.net](http://www.chrysocome.net/dd)

**Developer:** chrysocome.net

**dd for Windows** is a Windows port of the standard *nix `dd` tool that allows for block dumping of devices. Presumably written in C/C++, this version is specifically made for Windows and thus is not technically cross-platform. However, the outputs from native `dd` implementations should be entirely compatible. Development of this port is unknown, as releases are uploaded to the website with no other indication of source. It is assumed that they are unaltered builds of the `dd` main development versions.

By default, **dd for Windows** rips media to block-based `BIN` files. No additional information is included with the dumps.

For the purposes of Redump, **dd for Windows** does not meet the criteria for Redump compatibility since there is no guarantee that the media was dumped correctly or even in the correct format. No media information required for submission is included in the output files.
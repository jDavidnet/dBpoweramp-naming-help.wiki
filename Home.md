# dBpoweramp-naming-help
A guide to use the Dynamic Naming Syntax and Tools in dBpoweramp.

[dBpoweramp Music Converter & CD Ripper](https://www.dbpoweramp.com/) - Is a powerful audio management application and utility to batch rip, tag, and convert audio, video, and images.  It supports all of the major codecs, has a rich plugin interface, and is scriptable.  A companion app, PerfectTUNES, can help add missing Album Art covers, edit ID Tags, remove duplicate tracks, and compare your CD audio rip to an online database.

#### Table of Contents
 * [Function Summary](../Function-Summary)
 * [Common Tags, Values, Variables](../Common-Tag---Value---Variables)
 * [Code Examples](../Code-Examples)
 * [FAQ](../FAQ)

## Intro
The dBpoweramp Dynamic Naming feature provides a powerful but limited scriptable naming interface.  It's language seems to be a cross between a templating engine, and a functional scripting language.  This documentation hopes to improve on the software's documentation and enable more users to create the audio ontologies they desire.

#### Language Caveats
It has limited control flow, and some ability to nest statements; but, it does not seem to be a complete programing language.  The operators, functions, or control statements are in a pre-fix notation form -- similar to LISP.

Because dBpoweramp Dynamic Naming feature lacks the ability to create functions, store values for reuse or leverage modular code; code can get pretty complex and difficult to maintain.  I am writing this guide to correct, update and simplify the production of these scripts.

#### Example
Here is the CD Ripper Default Naming script
```
[IFVALUE]album artist,[album artist],[IFCOMP]Various Artists[][IF!COMP][artist][][]\[album]\[track] [artist] - [title]
```


## Reference Links
 * [illustrate's dBpoweramp dMC Naming doc](https://www.dbpoweramp.com/Help/dMC/Naming.htm)
 * [illustrate's dBpoweramp dMV Naming doc](https://www.dbpoweramp.com/Help/dMV/Naming.htm)
 * [illustrate's ID Tag Processing doc](https://www.dbpoweramp.com/help/Codec/DSP/help.htm#ID_Tag_Processing)
 * [illustrate's dBpoweramp Codec Central: Utility Codecs](https://www.dbpoweramp.com/codec-central-utility.htm)
   * [Audio Info R2](https://www.dbpoweramp.com/codec-central-utility.htm) - extract and present audio details as a list, or spreadsheet compatible tab delimited table   \[Requires Reference\]
   * [Arrange Audio R5](https://www.dbpoweramp.com/codec-central-utility.htm) - arranges audio files based on ID Tags   \[Requires Reference\]
   * [Calculate Audio CRC R3](https://www.dbpoweramp.com/codec-central-utility.htm) - displays a CRC generated from audio data, check audio files are identical
   * [Channel Split R2](https://www.dbpoweramp.com/codec-central-utility.htm) - extract multi-channel audio to single files
   * [ID Tag Update R5](https://www.dbpoweramp.com/codec-central-utility.htm) - update ID Tag version, type, or manipulate tags
   * [Length Split R2](https://www.dbpoweramp.com/codec-central-utility.htm) - split larger files into smaller chunks
   * [Replay Gain R5](https://www.dbpoweramp.com/codec-central-utility.htm) - Calculates volume gain and writes to ID Tags
   * [Tag From Filename R3](https://www.dbpoweramp.com/codec-central-utility.htm) - creates ID Tags from the filename

 * [ASCII Character Chart](https://theasciicode.com.ar/ascii-printable-characters/number-zero-ascii-code-48.html)

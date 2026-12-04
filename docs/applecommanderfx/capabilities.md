# Capabilities

AppleCommanderFX differs from AppleCommander, not only in the user interface, but also in the underlaying APIs. 
The ultimate goal is to shift all components over. During transition, this will hopefully help understand some of the 
non-visual differences.

### Disk image organizations

| Description | AppleCommander | AppleCommanderFX |
| :--- | :---: | :---: |
| 13-sector and 16-sector Nibble images (`*.nib`) | Yes | Yes |
| 13-sector DOS-ordered images (`*.d13`) | Yes | Yes |
| 140K DOS-ordered images (`*.do`, `*.dsk`, `*.d16`) | Yes | Yes |
| 140K ProDOS-ordered images (`*.po`) | Yes | Yes |
| 32MB ApplePC Hard Disk images (`*.hdv`) | Yes | Yes |
| Compressed images (`*.gz`) | Yes | Yes |
| Disk Copy Images (`*.dc`) | Yes | Yes |
| Universal Disk Images (`*.2mg`, `*.2img`) | Yes | Yes |
| WOZ Disk Image, version 1 and 2 (`*.woz`) - 5.25" only | Yes | Yes |

### Disk formats

| Description | AppleCommander | AppleCommanderFX |
| :--- | :---: | :---: |
| Apple Pascal (140K and 800K formats) | Read/Write | Read/Write/Format[^3] |
| CP/M (probably only 140K formats) | Read-only | Read-only[^4] |
| DOS (13-sector) | Read-only | Read-only[^4] |
| DOS (16-sector) | Read/Write | Read/Write[^4] |
| GameDOS | N/A | Read/Write/Format[^3] |
| Gutenberg Word Processor | Read-only | Read-only |
| NakedOS (see the [Super-Mon page](https://bitbucket.org/martin.haye/super-mon/wiki/Home)) | Read-only |  Read-only[^4] |
| ProDOS | Read/Write | Read/Write[^4] |
| SSI's RDOS (140K formats only) | Read-only | Read/Write/Format[^3] |
| UniDOS, OzDOS (800K formats only) | Read/Write | Read/Write[^4] |
| US-DOS | N/A | Read/Write/Format[^3] |

### Archive formats

| Description | AppleCommander | AppleCommanderFX |
| :--- | :---: | :---: |
| Apple Archive Format | N/A | Read-only |
| AppleSingle | Import/Export | Import/Export |
| Binary II | Sometimes[^5] | Read-only |
| BinSCII | N/A | Read-only |
| ShrinkIt | Read-only[^1] | Read-only[^2] |
| Zip | N/A | Read/Write/Create |

### File content types

> Pay attention to the footnotes. AppleCommanderFX tends to have more capabilities.

| Description | AppleCommander | AppleCommanderFX |
| :--- | :---: | :---: |
| AppleSoft | Yes[^6] | Yes[^7] |
| AppleSoft Variable File | No | Yes |
| AppleWorks DB | Yes | No |
| AppleWorks SS | Yes | No |
| AppleWorks WP | Yes | Yes[^8] |
| AppleWorks GS WP | Yes | Yes[^8] |
| Business BASIC | Yes | Yes[^7] |
| Disassembly | Yes | Yes[^9] |
| DHR | Yes | No |
| Formatted Assembly | Yes | No |
| Gutenberg WP | Yes | No |
| Hex | Yes | Yes |
| HGR | Yes | No |
| Integer BASIC | Yes | No |
| MBASIC | Yes | No |
| Pascal CODE | Yes | No |
| Pascal TEXT | Yes | Yes |
| QuickDraw2 Icon | Yes | No |
| Resource Forks | No | Yes[^10] |
| Shape Table | Yes | No |
| SHR | Yes | No |
| Teach | No | Yes |
| Text File | Yes | Yes |
| WordPerfect | No | Yes[^8] |


[^1]: The archive will be automatically extracted into a ProDOS disk.
[^2]: The archive will be handled in it's native format.
[^3]: When format is called out, this implies the the disk is bootable as well.
[^4]: The "legacy" implementations work through a _shim_ that maps the old APIs into the new APIs.
[^5]: If the archive contains a ShrinkIt archive, it will be extracted into a ProDOS disk.
[^6]: AppleSoft is colorized.
[^7]: All BASIC languages show `GOTO` and `GOSUB` line numbers as links to the target line number. They also have a "pretty print" option.
[^8]: All word processors display with an attempt at visual characteristics, allow controls to be toggled on/off (spaces, paragraph breaks, page breaks, etc); copy/paste can carry formatting into a word processor, if supported, otherwise plain text; and can export to PDF or HTML.
[^9]: Disassembly allows switching into a code mode where the disassembler tries to distinguish code from data; it also can hilight and annotate MLI calls.
[^10]: Resource forks are browsable, but only in the translated file stores. (ShrinkIt, for instance.)

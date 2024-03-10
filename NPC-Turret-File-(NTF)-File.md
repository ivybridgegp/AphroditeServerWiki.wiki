# NPC Turret File (NTF) File

Collection of turret states perhaps? Not entirely sure tbh

## Specification

The file is organised into blocks of data uniquely separated by a header number and string. The strings are the word Turret followed by a number (e.g. Turret0, Turret1 etc.)

### Header

|Name|Data Type|Note|
|-|-|-|
|File Signature|uint32|Magic number for the file type|
|Number of blocks|uint32|Number of blocks of data in the file|

### Blocks of Data

|Name|Data Type|Note|
|-|-|-|
|Unique ID|uint32|unique identifying number for the block of data|
|String|32 chars|unique string following the format TurretX where X is a positively increasing number. Null buffered string|
|State ID|uint32|Positively increasing number starting from 0 and incrementing by 1 with each block|
|Data|40 bytes|Unknown structure|
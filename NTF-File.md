Data structure related to Turret States

## Structure
|Name|Size|Description|
|-|-|-|
|File Signature|uint32|Unique file signature|
|Number of blocks|uint32|Number of data blocks in file|
|List of data blocks|Number of blocks x PPFBlock|List of data blocks|

### PPFBlock

|Name|Size|Description|
|-|-|-|
|Unique ID|uint32|unique block ID|
|Name|32 chars|Name of block|
|State|Uint32|Turret state ID?|
|Data|40 bytes|Data buffer. Don't know structure|
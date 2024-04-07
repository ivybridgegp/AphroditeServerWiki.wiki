The SPW file has two sub types; Special Spawn and Special Spawn Server. The names suggest locations for placing items that re-appear after use. The classic example is Players and this fits as there are strings in the file such as TDM_SPAWN and DEM_SPWN which suggest spawn locations for players. Further strings such as BOMB_DEM03_A and BOMB_DEM03_B suggest it also holds locations for where bombs can be defused.

There are further strings of the format GROUP_NX (e.g. GROUP_N1) and GROUP_NONAME which suggests these spawns are sometimes arranged into categories. Blocks of data can have multiple groups assigned.

The contained data seems to be coordinates organised into XYZ position and XYZW rotation pairs. However the number of coordinates seems to vary between sections with no obvious pattern.

## Special Spawn
### Header
|Name|Size|Description|
|-|-|-|
|Header|Uint32|Magic bytes|

### Spawns
|Name|Size|Description|
|-|-|-|
|Group strings|List of Strings|Series of strings indicating which groups the spawn belongs to|
|Coordinates|Series of CoordinatePairs|Series of Coordinate Pairs|
|Extra Data|Bytes|Extra data|

### CoordinatePairs

|Name|Size|Description|
|-|-|-|
|X|float32|X coordinate|
|Y|float32|Y coordinate|
|Z|float32|Z coordinate|
|X theta|float32|X rotation coordinate|
|Y theta|float32|Y rotation coordinate|
|Z theta|float32|Z rotation coordinate|
|W theta|float32|W rotation coordinate|

## Special Spawn Server
### Structure
|Name|Size|Description|
|-|-|-|
|Number of sections|uint32|Number of spawns in the file|
|ID 1|Uint32|Block ID?|
|ID 2|Uint32|Block ID?|
|ID 3|Uint32|Block ID?|
|ID 4|Uint32|Block ID?|
|ID 5|Uint32|Block ID?|
|ID 6|Uint32|Block ID?|
|ID 7|Uint32|Block ID?|
|ID 8|Uint32|Block ID?|
|Coordinates|Series of CoordinatePairs|Series of Coordinate Pairs|
|Tailing FF FF FF FF|series of uint32|8 blocks of FF FF FF FF that seem to terminate a block|

IDs can be FF FF FF FF indicating they're not used

One theory is that the IDs indicate some type of connection relationship.

When the number of blocks is 1, only two IDs are used and they're both 0 indicating a relationship only to itself

![image](https://github.com/ivybridgegp/AphroditeServerWiki/assets/25090988/3327c793-a563-4661-85b7-add7fdd6037c)

When the number of blocks is 5, 6 Ids are used suggesting a connection to a root block with ID 0.

![image](https://github.com/ivybridgegp/AphroditeServerWiki/assets/25090988/8ca13f17-5385-47f4-895e-7bd1a73d5274)

The IDs referenced perhaps suggest distance?

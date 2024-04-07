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

|Name|Size|Description|
|-|-|-|

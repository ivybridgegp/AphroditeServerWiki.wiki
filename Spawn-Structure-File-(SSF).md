## Structure
|Name|Size|Description|
|-|-|-|
|Build Date|uint32|Version Number|
|unk00|uint32|Unknown number|
|fieldA|uint32||
|fieldB|uint32||
|List of spawn entries|fieldA + fieldB SpawnSystemEntry entries|First set of SpawnSystemEntry|
|Skip|4 bytes||
|Spawn team A locations|21 SpawnSystemEntry entries|Locations for Team A|
|Spawn team B locations|21 SpawnSystemEntry entries|Locations for Team B|
|Bomb Locations|Array of two SpawnSystemBomb items|Locations for bombs in demolition game mode|

### SpawnSystemEntry
Structure containing the position and rotation of the spawn location

The rotation is in terms of game engine Quarternions

|Name|Size|Description|
|-|-|-|
|X Pos|float32|X position|
|Y Pos|float32|Y position|
|Z Pos|float32|Z position|
|X rot|float32|X rotation|
|Y rot|float32|Y rotation|
|Z rot|float32|Z rotation|

### SpawnSystemBomb

Structure containing the position and rotation of the bomb location

|Name|Size|Description|
|-|-|-|
|X Pos|float32|X position|
|Y Pos|float32|Y position|
|Z Pos|float32|Z position|
|X rot|float32|X rotation|
|Y rot|float32|Y rotation|
|Z rot|float32|Z rotation|
|NIF Model Name|16 chars|Name for bomb NIF File|

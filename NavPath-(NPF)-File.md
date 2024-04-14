Some sort of navigation file with other data.

Currently only the first data section (which seems to be a series of coordinates) has been parsed

## Header

|Name|Size|Description|
|-|-|-|
|Header|uint32||
|Max ID|uint32|Max coordinate node ID|

You load the file by iterating through the nodes until you've finished loading the one with the maxID.

## Coordinate Node

|Name|Size|Description|
|-|-|-|
|Node ID|uint32|Unique node ID|
|X|4 byte, single precision float|X coordinate|
|Y|4 byte, single precision float|Y coordinate|
|Z|4 byte, single precision float|Z coordinate|

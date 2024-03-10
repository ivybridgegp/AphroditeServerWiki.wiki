# Environment Variable File (EVF)

A file that contains what NIF files and animations are needed for a given map.

The data is organised into blocks around specific NIF files. Each data block has sub strings believed to be related to specific animations. So far the unique strings are:
* object
* crack
* debris

Each data block seems to have set of zeroes padding the end ensuring a minimum size.

## Header

|Name|Data Type|Note|
|-|-|-|
|Number of blocks|uint32|Number of blocks of data|
|Header-ID pairs|Number of blocks x (uint32, uint32) pairs|Series of pairs of numbers with the block ID followed by a second number|

## Data Block

|Name|Data Type|Note|
|-|-|-|
|Block Header|uint32|Unique header bytes|
|NIF Filename|32 chars|Null terminated string referencing a NIF file in a zero padded buffer|
|Header|uint32|Unique ID that matches one of the ones in the header|
|ID|uint32|Unique header that matches one of the ones in the header|
|Coordinates?|Vector3, float32|Coordinates of where to call?|
|n1|uint32|Unknown|
|n2|uint32|Unknown|
|n3|uint32|Unknown|
|n4|uint32|Unknown|
|n5|uint32|Unknown|
|n6|uint32|Unknown|
|object|null terminated string|always says object|
|TBD|TBD|TBD|
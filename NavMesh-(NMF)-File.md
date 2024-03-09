# Nav Mesh Files (NMF)

NMF files contain the coordinates for the vertexes that make up a navigation mesh. Their structure suggests more of a binary tree than a full blown mesh though. The file seems to be used for specific assets types in the game as there are other navigation files like TPN files which specifically reference the spider drones.

The data is organised into two main blocks; coordinates and metadata.

## Specification
### Header
|Name|Data Type|Note|
|-|-|-|
|Signature|uint32|Magic number to identify the file type
|n1|uint32|Unknown number|
|n2|uint32|Unknown number|
|n3|uint32|Unknown number|

### Coordinates

The coordinates are organised into smaller blocks of data delimited by 0xFF FF FF FF so are colloquially known as F-blocks.

Coordinates have an ID and followed by 3 Vector3 coordinates. Generally there is a "parent" node fully defined and then two "child" node references which represent vertexes connected to it. There can be more than 2 node references.

*This isn't a complete specification*

#### Parent
|Name|Data Type|Note|
|-|-|-|
|Header|uint32|Header number for the node. Don't know what the exact contents|
|Unique ID|uint32|ID number for the node|
|Point1|Vector3, float32|Three float32, single floating point numbers representing coordinates|
|Point2|Vector3, float32|Three float32, single floating point numbers representing coordinates|
|Point3|Vector3, float32|Three float32, single floating point numbers representing coordinates|
|b1|uint16|ID of node it's connected to|
|b2|uint16|ID of node it's connected to|
|b3|uint16|ID of node it's connected to|
|c1|uint32|Unknown|
|c2|uint32|Unknown|
|c3|uint32|Unknown|
|c4|uint32|Unknown|
|Bunch of zeroes|11 bytes|
|f1|Vector3, float32|Three float32, single floating point numbers representing coordinates|
|f2|Vector3, float32|Three float32, single floating point numbers representing coordinates|

#### Node reference
|Name|Data Type|Note|
|-|-|-|
|Unique ID|uint32|ID number for the node|
|Point1|Vector3, float32|Three float32, single floating point numbers representing coordinates|
|Point2|Vector3, float32|Three float32, single floating point numbers representing coordinates|
|Extra|28 bytes|Unknown purpose|

### Metadata

Haven't parsed this yet
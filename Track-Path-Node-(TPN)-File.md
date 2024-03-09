# TPN File

Another navigation file mostly associated with the spider drones. Has more data points generally than the NMF files so has a denser mesh. Closer to a mesh file as it has a denser amount of points and they can be connected together to form a full set of triangles.

Like NMF files it contains the coordinates and metadata.

*This is not a complete specification*

## Specification
### Header
|Name|Size|Note|
|-|-|-|
|Max ID|uint32|Max node ID in the file|
|Unknown|4 bytes|Unknown number|

### Nodes

|Name|Size|Note|
|-|-|-|
|Node ID|uint32|Unique ID for the node|
|Coordinate|Vector3, float32|XYZ coordinate for the node|
|Data|4 bytes|Additional data. Unknown purpose|
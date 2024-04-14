## Structure

|Data|Size|Description|
|-|-|-|
|Number of sections|uint32|Number of data sections|
|Blocks|List of WPFBlockList|Blocks of data|

### WPFBlockList
|Data|Size|Description|
|-|-|-|
|ID|uint32|Block ID|
|NIF Model Name|null terminated string|NIF Model name|
|Data|0x41 bytes|Data at top of block|
|Sub blocks|5 WPFBlock|Sub blocks associated with specific model modes?|

Each block of data has subsections with strings like glass, glass crack, glass debris etc.
Can contain empty blocks.

### WPFBlock
|Data|Size|Description|
|-|-|-|
|Name|Null terminated string|Sub block name|
|Data|0x20 - name.length -1|Block of data|

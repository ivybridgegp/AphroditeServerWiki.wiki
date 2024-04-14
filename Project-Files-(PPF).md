All PPF files contain AT3 at the start suggesting a proprietary audio format

All PPF files reference a TGA project file of some type. Location is so far consistent

## Structure

|Name|Data Type|Description|
|-|-|-|
|AT3|4 chars|Null terminated string that is AT3|
|SOH|7 chars|The chars SOH followed by 5 NULLS|
|Skip|0x181|Skip ahead to data|
|FileName|0x1df|File path to TGA file|
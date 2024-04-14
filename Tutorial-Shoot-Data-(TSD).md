# Tutorial Shoot Data (TSD)

Name inferring the purpose is currently just a guess. Only occurs twice (TutShootBot1.tsd, TutShootBot.tsd) in the World.DAT file so the current guess is that it's used as a global reference for all maps.

IDs are in little endian when compared to TutorialStep.txt file

## Structure

|Name|Size|Description|
|-|-|-|
|Version|uint32|Version or file signature|
|Number of sections|uint32||
|Big Endian|uint32|Flag to indicate if it's big endian (true) or little endian (false)|
|Data|List of TSDBlock||

## TSDBlock

Not 100% sure

|Name|Size|Description|
|-|-|-|
|Unique ID|uint32|unique ID of the component|
|unk00|uint32||
|unk01|uint32||
|X|float32|?|
|Y|float32|?|
|Z|float32|?|
|unk02|uint32|?|
|unk03|uint32|?|


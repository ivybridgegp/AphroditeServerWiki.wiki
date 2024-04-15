# Tutorial Shoot Data (TSD)

Name inferring the purpose is currently just a guess. Only occurs twice (TutShootBot1.tsd, TutShootBot.tsd) in the World.DAT file so the current guess is that it's used as a global reference for all maps.

IDs are in little endian when compared to TutorialStep.txt file

## TutShootBotTSD Structure

|Name|Size|Description|
|-|-|-|
|Version|uint32|Version or file signature|
|Number of sections|uint32|Number of sections in the file|
|Event blocks|Number of sections x EventBlock||

### EventBlock

Seemingly position and rotation data for the events

Not clear whether the sequential nature of the event IDs implies chronology

Each event block has 4 pairs of (guessing) position and rotation. Does this suggest corners of an area?

|Name|Size|Description|
|-|-|-|
|Unique ID|uint32|unique ID of the component|
|unk00|uint32||
|ID|uint32|Unique ID for event block|
|unk01|uint32||
|unk02|uint32||
|PX1|float32|X Position of event|
|PY1|float32|Y Position of event|
|PZ1|float32|Z Position of event|
|RX1|float32|X Rotation of event|
|RY1|float32|Y Rotation of event|
|RZ1|float32|Z Rotation of event|

|PX2|float32|X Position of event|
|PY2|float32|Y Position of event|
|PZ2|float32|Z Position of event|
|RX2|float32|X Rotation of event|
|RY2|float32|Y Rotation of event|
|RZ2|float32|Z Rotation of event|

|PX3|float32|X Position of event|
|PY3|float32|Y Position of event|
|PZ3|float32|Z Position of event|
|RX3|float32|X Rotation of event|
|RY3|float32|Y Rotation of event|
|RZ3|float32|Z Rotation of event|

|PX4|float32|X Position of event|
|PY4|float32|Y Position of event|
|PZ4|float32|Z Position of event|
|RX4|float32|X Rotation of event|
|RY4|float32|Y Rotation of event|
|RZ4|float32|Z Rotation of event|

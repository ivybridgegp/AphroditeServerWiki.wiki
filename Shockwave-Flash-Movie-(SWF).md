# Shockwave Flash Movie (SWF)

Defunct animation format called Adobe Flash file format that was used for multimedia, vector graphics and [ActionScript](https://en.wikipedia.org/wiki/ActionScript).

This is used for animation like triggering the Gacha, popups and daily events.

## Specification

A copy of the SWF File Format specification can be found [here](https://archive.org/details/swf-file-format-spec/mode/2up) on Archive.org.

## Tools

[SwfDotNet](https://github.com/lvaleriu/SwfDecompiler/tree/master) has proved very useful in listing contents and decompiling the assets.

## Referenced Datatypes
### RECT
Structure representing a Rectangular region

|Field|Type|Comment|
|-|-|-|
|Nbits|5 bytes|Number of bits for each field|
|Xmin|Nbits|x min position for rectangle in twips|
|Xmax|Nbits|x max position for rectangle in twips|
|Ymin|Nbits|y min position for rectangle in twips|
|Ymax|Nbits|y max position for rectangle in twips|

## Header
|Field|Type|Comment|
|-|-|-|
|Signature|3 * chars|Signature string indicating if the file is compressed or not
|Version|byte|Single byte file version|
|File Length|uint32|Decompressed length of the file in bytes ubckyding header|
|Frame Size|[RECT](#rect)|Frame size in twips|
|Frame Rate|uint16|Actually a floating point number 8.8 for the number of frames per second|
|Frame Count|uint16|Total number of frames in file|

### Signature 
3 characters indicating the type of SWF file
    + FWS: Uncompressed
    + CWS: Data after the FileLength field was compressed using the ZLIB open standard
    + ZWS: Data after the FileLength field was compressed using the LZMA open standard
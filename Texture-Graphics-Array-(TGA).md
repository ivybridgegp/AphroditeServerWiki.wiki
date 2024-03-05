# Truevision TGA Image Format

TGA is a raster graphics format commonly seen on older PC and macOS systems

Good link for more info and where the file specification is from [https://en.wikipedia.org/wiki/Truevision_TGA](https://en.wikipedia.org/wiki/Truevision_TGA)

This is used to store textures in the game

## File Specification
### Header (18 bytes)

|Field no. | Length | Field name | Description| Heading |
| -- | -- | -- | --| -- |
|1 | 1 byte | ID length | Length of the image ID field| [Image ID Length](#image-id-length) |
|2 | 1 byte | Color map type | Whether a color map is included| [Colormap Type](#colormap-type) |
|3 | 1 byte | Image type | Compression and color types| [Image Field](#image-field) |
|4 | 5 bytes | Color map specification | Describes the color map| [Colormap Specification](#colormap-specification) |
|5 | 10 bytes | Image specification | Image dimensions and format| [Image Specification](#image-specification) |

#### Image ID length
First byte is the size of the field

#### Colormap Type
- 0 : No colormap
- 1 : Has colormap
- Between 2 - 127 : TrueVision colormap
- Between 128 - 255 : Available for developer use

#### Image Field
Possible Values
- 0 : No image data
- 1 : Uncompressed color-mapped image
- 2 : Uncompressed true-color image
- 3 : Uncompressed grayscale image
- 9 : Run-length encoded color-mapped image
- 10 : Run-length encoded true-color image
- 11 : Run-length encoded grayscale image

#### Colormap Specification
- First Entry Index (2 bytes, int16) : Index of first colormap entry that is included
- Colormap Length (2 bytes, int16) : Number of entries in the colormap
- Colormap Size (1 byte, short) : Number of bits per entry

#### Image Specification
- XOrigin (2 bytes, int16) : Abs coordinate of the lower-left corner for displays where origin is at the lower left
- YOrigin (2 bytes, int16) : As for X-origin
- Image Width (2 bytes, int16) : Width in pixels
- Image Height (2 bytes, int16) : height in pixels
- Pixel Depth (1 byte, short) : Bits per pixel
- Image descriptor (1 byte, short): Bits 3-0 give the alpha channel depth, bits 5-4 give pixel ordering
    + If Bit 4 is 1, then it's right-to-left pixel ordering
    + If Bit 5 is 1, then pixels are ordered top-to-bottom
    + Data is organised Little-Endian

### Image Data (Image Width * Image Height * (PixelDepth / 8)
Array of bytes following the specification listed before
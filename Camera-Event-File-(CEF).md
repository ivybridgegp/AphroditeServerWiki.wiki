# Camera Event File
File is composed of a series of a blocks of data

Exact purpose is unknown
## File Specification
### Header
- Version (4 bytes, uint32)
- MagicNumber (4 bytes, uint32)
- Set of zeroes (36 bytes)
### Data Blocks
- ID (4 bytes, uint32)
- Header (4 bytes, uint32)
- Data (148 bytes, byte array)
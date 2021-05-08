# ASTS Chunk
Working Title: 'Audio Streamable Sounds' Chunk

Regardless of what the ASTS means, these files store audio clips.

## File Layout
ASTS File's pack the clip's meta and the data fields separately;
* ASTS Header
* ASTS Clip Headers
* ASTS Clip Data



## Header Layout
| Start | Size | Type | Name         |
| ---:  | ---: | :--- | :---         |
| 0     | 4    | int32 | Clip Count  | 
| 4     | 1    | bool  | Sparse Flag | 

### Clip Count
The number of clips in the file.

### Sparse Flag
Whether Clip data is stored in the archive. If this is true, ASTS Clips also have a data field in the file.

As far as I can tell, all files in EG2 use this instead of the Unknown Flag in the clip Header to mark whether data is included in the file.

# ASTS Clip
As mentioned in File Layout, the Clip Header is not immediately followed by the Clip data, all headers are written first, then clip data is written.

## Clip Header Layout
| Start | Size | Type | Name   |
| ---:  | ---: | :--- | :---   |
| 0     | X+P | string | Clip Name/Path |
| Xp   | 1 | bool | Unknown Flag |
| Xp+1 | 4 | int32 | Clip Size |
| Xp+5 | 4 | bytes | Unknown Word |

### Clip Name/Path
This is the name of the clip, or more accurately, the virtual path to the clip.

This is a UTF-8 Encoded, Null-Terminated string, which is padded to be a multiple of 4 bytes.

EG. "Test" would be written as "Test\0x00", and then padded to "Test\0x00\0x00\0x00\0x00"

### Unknown Flag
This is a one byte flag, with an unknown meaning. It may represent a 'sparse clip flag' when the header's sparse flag isn't set. No file uses this instead of the header's sparse flag. The value is only 0x00 or 0x01 which makes it look like a boolean field.

### Clip Size
The size of the data in bytes.

### Unknown Word
4 bytes with an unknown purpose. May be a checksum, or a unique ID.

Checksums tested: Crc32, Adler-32, Sum24, Sum32

## Clip Data Layout
| 0     | X | bytes | Clip Data |

### Clip Data
The raw bytes of the clip file.

All clips data in EG2 appears to be Compressed WAV files, using 'Microsoftt ADPCM' format. Other formats may be allowed, further testing is required.


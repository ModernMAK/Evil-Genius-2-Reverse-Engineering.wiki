# HTXT Chunk
Working Title: 'H Text' Chunk
These files store strings.
## File Layout
* Header
* HStrings
* Keys

## Header Layout
| Start | Size | Type | Name         |
| ---:  | ---: | :--- | :---         |
| 0     | 4    | int32 | HString Count | 
| 4     | 4    | bytes | Unknown X | 
| 8     | 4    | int32 | HString Size  | 
| 12    | 4    | int32 | Language ID | 

### HString Count
The number of HStrings in the file.

### Unknown X
A 4 byte value. X is used to seperate this from the unknown in an HString

### HString Size
The number of bytes the HStrings use. 

This does not include the 4 bytes for the unknown, or the bytes to store the key. 

The full size would be HString Size + 4 * HString Count.

### Language ID
An integer representing a unique ID for language codes. 

These were gathered after changing the games language on steam, but whether these codes are defined by steam, the Rebellion Engine team, or a specification is unclear.

## Keys Layout
| Start | Size | Type | Name         |
| ---:  | ---: | :--- | :---         |
| 0     | X+P    | string | File Key |
| Xp    | 4      | int    | Keys List Size |
| Xp + 4| Y    | List[string]   | Keys     |

### File Key
A UTF-8 Encoded, Null-Terminated string, padded to a multiple of 4 bytes.

This key is typically also the name of the file, making it easy to spot.

### Keys List Size
The size of the keys list string in bytes.

### Keys
A list of strings, each string is Null-Terminated, but not padded.

The size of the list should match the HString count.

# HString
## Layout
| Start | Size | Type | Name   |
| ---:  | ---: | :--- | :---   |
| 0     | 4 | bytes | Unknown Y |
| 4   | X+P | bool | Text |
| N/A | Y | string | Key |

### Unknown Y
A 4 byte value. Y is used to separate this from the unknown in an HText's Header

### Text 
A UTF-16 (Little Endian) encoded string, padded to a multiple of 4 bytes.

This text has some proprietary Unicode characters, which allow the text to be colored in-game or use icons. But currently, I don't know what they mean.

### Key
These are found in the HText Key's section.

They are unique names or virtual paths to the strings.


## HTPR
This chunk seams to be tightly related to HTPR chunks; leaving this here until I add HTPR
HTPR ~ HText Pointer
Chunk with one UTF-8 Null Terminated, Padded string and nothing else
  These strings should be one of the keys to the other files

# Chunk Header
All chunks have this header (except for the [[EOF-Chunk|End Of File Chunk]]), and it is always 16 bytes.

## Layout
| Start | Size | Type | Name |
| ---:  | ---: | :--- | :---  |
| 0     | 4    | string | Chunk Format | 
| 4     | 4    | int32 | Chunk Size | 
| 8     | 4    | int32 | Version  | 
| 12    | 4    | bytes | Reserved  | 

### Chunk Format
A 4 letter ASCII (or UTF-8) code which describes the format of the chunk.

This is a 'magic word' and should always be human readable in a hex editor.
Some magic words do not use the full 4 letters, spaces are used to pad the word.

### Chunk Size
The size of the chunk in bytes, **INCLUDING** the header.

### Version
Firstly, I haven't actually confirmed if this is a version field, but assuming it is...

The version of the chunk; used to differentiate parsers. I can only imagine this field is for backwards compatibility if they upgrade the engine mid-game.

### Reserved
This value is a reserved field. Its meaning varies depending on the chunk format. 

When unused, this should be 0x00000000.


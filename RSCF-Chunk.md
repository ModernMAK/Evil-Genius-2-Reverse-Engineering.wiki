# RSCF Chunk
Resource File Chunk

Stores a BLOB (Binary Large OBject); commonly used for images.
Do not rely on extensions in the BLOB name to determine file type; in EG2, many .tga files are actually .DDS files

## Layout
| Start | Size | Type | Name         |
| ---:  | ---: | :--- | :---         |
| 0     | 4    | bytes | Unknown A   | 
| 4     | 4    | bytes | Unknown B   | 
| 8     | 4    | int32 | BLOB Size   |
| 12    | X+P  | string | BLOB Name  |
| Xp + 12    | Y  | bytes | BLOB     |
 

### Unknown A
A 4-byte word, it describes the blob, but I'm unclear as to how. 

### Unknown B
A 4-byte word, it describes the blob, but I'm unclear as to how. 

### BLOB Size
The size of the BLOB in bytes.

### BLOB Name
Name or virtual path to the file.

### BLOB
The raw byte data of the file.


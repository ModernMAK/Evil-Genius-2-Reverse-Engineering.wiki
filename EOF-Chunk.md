# EOF Chunk

The End-Of-File Chunk is a chunk with a special [[Chunk Header]] and no data.

## Layout
| Start | Size | Type | Name |
| ---:  | ---: | :--- | :---  |
| 0     | 4    | bytes | Chunk Format | 


The Format field will always be 0x00 0x00 0x00 0x00.


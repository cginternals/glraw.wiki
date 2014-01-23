### General Format
`uint16` Magic number (`0xC6F5`)  
`uint64` Raw data position (offset)  
_Properties_  
`Raw data`

### Properties Format

`uint8` Property Type ID  
`string` Key (null-terminated)  
_Value_

### Property Types

1 - `int32`    
2 - `double`  
3 - `string` (null-terminated)

### Endianness
Numbers are saved with little endian.
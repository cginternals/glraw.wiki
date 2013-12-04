### General Format
`uint32` Magic number (`0xC6F5`)

`uint64` Raw data position (offset)

`properties`

`Raw data`

### properties format

`uint8` property type

1 - `int32`

2 - `double`

3 - `string` (null-terminated)

`key` null-terminated string

`value` depends on type

`int32` Integer value

### Endianness
Numbers are saved with little endian.
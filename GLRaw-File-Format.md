### General Format
`int32` Magic number (`"c6f5"`)

`uint64` Raw data position

`uint32` Number of string properties

_String properties_

`uint32` Number of integer properties

_Integer properties_

`uint32` Number of double properties

_Double properties_

`Raw data`

### String property format
`uint32` Byte size for Utf-8-encoded key string

Utf-8-encoded, null-terminated key string

`uint32` Byte size of Utf-8-encoded value string

_Utf-8-encoded, null-terminated value string_

### Integer property format
`uint32` Byte size for Utf-8-encoded key string

_Utf-8-encoded, null-terminated key string_

`int32` Integer value

### Double property format
`uint32` Byte size for Utf-8-encoded key string

_Utf-8-encoded, null-terminated key string_

`double` Double value

### Endianness
Numbers are saved with little endian.
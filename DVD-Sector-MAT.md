# General

* Loading screen text: _Loading materials_
* Contains information about the materials each area consists of?

# Structure

```c
struct DvdMatHeader
for (DvdMatHeader.entry_count)
{
    struct Entries_00
    for (Entries_00.entry_count)
    {
        uint8_t type
        if (type == 0x08)
        {
            struct Entries_01_type_1
        }
        else
        {
            struct Entries_02_type_2
        }
    }
}
```

## struct DvdMatHeader

```c
uint32_t   version
uint32_t   entry_count
```

* `version` must be `0x04`

## struct Entries_00

```c
uint16_t   unk_word_00
uint16_t   entry_count
```

## struct Entries_01

```c
uint8_t   ns_type
if (ns_type == 0x08)
{
    uint16_t   unk_word_00
    uint16_t   coord_count
    for (coord_count)
    {
        uint8_t   y
        uint8_t   x
    }
}
else
{
    uint32_t   unk_dword_00
    uint32_t   unk_dword_01
    uint8_t    unk_byte_00
    uint32_t   unk_dword_02
    uint16_t   coord_count
    for (coord_count)
    {
        uint8_t   y
        uint8_t   x
    }
}
```

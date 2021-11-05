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

```
uint32_t   version
uint32_t   entry_count
```

* `version` must be `0x04`

## struct Entries_00

```
+0x00 :     unk_word_00     [WORD]
+0x02 :     entry_count     [WORD]
```

## struct Entries_01

```
+0x00 :     ns_type     [BYTE]
if (ns_type == 0x08)
{
    +0x01 :     unk_word_00     [WORD]
    +0x03 :     coord_count     [WORD]
    +0x05 :     [y, x]          [WORD] * coord_count
}
else
{
    +0x01 :     unk_dword_00     [DWORD]
    +0x05 :     unk_dword_01     [DWORD]
    +0x09 :     unk_byte_00      [BYTE]
    +0x0A :     unk_dword_02     [DWORD]
    +0x0E :     coord_count      [WORD]
    +0x10 :     [y, x]           [WORD] * coord_count
}
```

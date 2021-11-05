# General

* Loading screen text: _Loading scripts_
* Contains mission scripts

# Structure

```c
struct DvdScrpHeader
for (DvdScrpHeader.entry_count) {
    struct DvdScrpEntry
}
```

## struct DvdScrpHeader

```c
0x00   uint32_t   version       4
0x04   uint16_t   entry_count   2
```

* `version` must be `0x01`

## struct DvdScrpEntry

```c
0x00   uint16_t    first_word   2
if (first_word == 0x01)
{
    first_word --> ?
    0x02   uint16_t? _unknown_word_01   2
    0x04   uint16_t? _unknown_word_02   2
    0x06   uint16_t? _unknown_word_03   2
    0x08   uint16_t? _unknown_word_04   2
    0x0A   uint8_t?  _unknown_byte_00   1
}
else
{
    first_word --> coord_count
    0x02                     uint16_t[2]   y_and_x             4 * coord_count
    0x02 + 4 * coord_count   uint16_t      _unknown_word_01    2
    0x04 + 4 * coord_count   uint16_t      _unknown_word_02    2
    0x06 + 4 * coord_count   uint8_t       classname_present   1
    if (classname_present == 0x01)
    {
        0x07 + 4 * coord_count   uint16_t   classname_length    2
        0x09 + 4 * coord_count   char[]     classname           classname_length
    }
}
```

# Example (level_01.dvd)

```
[+] coord_count = 0x0006
[(920, 806), (900, 826), (922, 842), (883, 872), (846, 809), (882, 785)]
[+] _unknown_word_01 = 0x0000
[+] _unknown_word_02 = 0x0000
[+] classname_present = 0x01
[+] classname = "Zone_Boxeur_Ko_54709ec"
```

* `Zone_Boxeur_Ko` means "boxer area".
* If we draw a pink crosshair at those coordinates, it appears near the boxer area.
* Looks like those coordinates are here to "delimit" script execution.

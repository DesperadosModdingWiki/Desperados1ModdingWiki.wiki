# General

* Loading screen text: _Loading scripts_
* Contains mission scripts

# Structure

```c
struct DvdScrpHeader
for (DvdScrpHeader.entry_count):
    struct DvdScrpEntry
```

## struct DvdScrpHeader

```c
uint32_t   version
uint16_t   entry_count
```

* `version` must be 0x01

## struct DvdScrpEntry

```c
uint16_t                              first_word
if (first_word == 0x01)
    uint16_t                          unk_word_01
    uint16_t                          unk_word_02
    uint16_t                          unk_word_03
    uint16_t                          unk_word_04
    uint8_t                           unk_byte_00
else:
    for (first_word):
        uint16_t                      y
        uint16_t                      x
    uint16_t                          unk_word_01
    uint16_t                          unk_word_02
    uint8_t                           classname_present
    if (classname_present == 0x01):
        uint16_t                      classname_length
        char[classname_length]        classname
```

# Example (level_01.dvd)

```
[+] coord_count = 0x0006
[(920, 806), (900, 826), (922, 842), (883, 872), (846, 809), (882, 785)]
[+] unk_word_01 = 0x0000
[+] unk_word_02 = 0x0000
[+] classname_present = 0x01
[+] classname = "Zone_Boxeur_Ko_54709ec"
```

* `Zone_Boxeur_Ko` means "boxer area".
* If we draw a pink crosshair at those coordinates, it appears near the boxer area.
* Looks like those coordinates are here to "delimit" script execution.

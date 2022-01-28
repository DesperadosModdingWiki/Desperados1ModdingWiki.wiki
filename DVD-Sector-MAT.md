# General

* Loading screen text: _Loading materials_
* Contains information about the materials each area consists of?

# Structure

```c
struct MatSectorheader
for (MatSectorheader.num_sections):
    struct SectionHeader
    for (SectionHeader.num_entries):
        struct Material
```

## struct MatSectorHeader

```c
uint32_t version
uint16_t num_sections
```

* `version`
  * Always`0x04`
* `num_sections`
  * So far unknown what a section really is

## struct SectionHeader

```c
uint16_t unk_word_00
uint16_t num_entries
```

## struct Material

```c
uint8_t type
uint16_t unk_word_00
if (type != 0x08):
    uint8_t unk_byte_00
    uint8_t unk_byte_01
    uint8_t unk_byte_02
    uint8_t unk_byte_03
    uint8_t unk_byte_04
    uint8_t unk_byte_05
    uint8_t unk_byte_06
    uint32_t unk_dword_00
uint16_t coord_count
for (coord_count):
    struct Coord2d
```

## struct Coord2d

```c
uint16_t x
uint16_t y
```
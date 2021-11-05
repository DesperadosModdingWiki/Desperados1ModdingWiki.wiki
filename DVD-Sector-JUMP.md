# General

* Loading screen text: _Loading jump zones_
* Contains information about jump locations where you can jump onto a horse from a roof or balcony
* IDA VA (virtual address?): 0x004EFF80

# Structure

```c
struct DvdJumpHeader header
for (header.entry_count):
    struct DvdJumpEntry entry
    if (entry.unk_word_cc > 1):
        for (JUMP.unk_word_cc - 1):
            struct DvdJumpRoofBalcony
struct DvdJumpSounds sounds
struct DvdJumpExclamations exclamations
```

* Do `sounds` and `exclamations` really belong here?

## struct DvdJumpHeader

```c
uint32_t version
uint16_t entry_count
```

* `version` must be 0x01.

## struct DvdJumpEntry

```c
uint16_t unk_word_aa
uint16_t unk_word_bb
uint16_t unk_word_cc
uint16_t y
uint16_t x
uint16_t unk_word_ff
uint16_t unk_word_gg
uint16_t unk_word_hh
struct DvdJumpRoofBalcony[unk_word_cc - 1] roofs_balconies
uint16_t unk_word_ii
uint16_t unk_word_jj
struct DvdJumpCoordList coord_list
```

## struct DvdJumpRoofBalcony

```c
uint16_t x
uint16_t y
uint16_t unk_word_cc
uint16_t unk_word_dd
uint16_t unk_word_ee
```

## struct DvdJumpCoordList

```c
uint16_t entry_count
struct DvdJumpCoord[entry_count]
```

## struct DvdJumpCoord

```c
uint16_t y
uint16_t x
```

# Example

No example yet.

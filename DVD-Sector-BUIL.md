# General

* Loading screen text: _Loading buildings_
* Contains information about buildings, doors, trapdoors etc.

# Structure

```c
struct DvdBuilHeader header
for (header.building_count):
    struct DvdBuilBuildingEntry entry
    for (entry.door_count):
        struct DvdBuilDoorEntry
        struct DvdBuilDoorFrontEntry
        struct DvdBuilDoorOnEntry
        struct DvdBuilDoorInEntry
uint16_t unk_entry_count
for (unk_entry_count):
    struct DvdBuilUnknownEntry
```

* It seems that the unknown entries are strongly related to temporary obstacles in the map, such as locked doors, structures that can be blown up and mission/task areas the player has to stay within (such as in the tutorial levels).
* The unknown entries can also be related to fixed positions of characters.
* The size of the unknown entries after the entry count seems to be a multiple of 40 bytes in most cases, so that is probably a pretty good starting point for further investigation.

## struct DvdBuilHeader

```c
uint32_t version
uint16_t building_count
```

* `version` is untested.
* `building_count` isn't the number of buildings on the map. Instead, in this context "building" simply means an indoor space that has one or more doors connected to one another that can be used to enter and exit the building.

## struct DvdBuilBuildingEntry

```c
uint16_t unk_word_00
uint16_t unk_word_01
uint16_t[unk_word_01] array_ns
uint16_t door_count
```

* `unk_word_01` is the number of something
* It looks like `unk_word_01` could be the number of characters inside the building. The following entries could be information about the characters.

## struct DvdBuilDoorEntry

```c
uint8_t unk_byte_00
uint8_t unk_byte_01
uint8_t unk_byte_02
uint8_t unk_byte_03
uint8_t unk_byte_04
uint8_t unk_byte_05
uint8_t unk_byte_06
uint8_t unk_byte_07
uint8_t unk_byte_08
uint8_t unk_byte_09
uint16_t coord_count
uint16_t[coord_count] y_x_pairs
```

* Suspected values for `unk_byte_00`:
```c
0x01 door?
0x02 trapdoor?
```

## struct DvdBuilDoorFrontEntry

```c
uint16_t id_points
uint16_t y
uint16_t x
uint16_t unk_word_00
uint16_t unk_word_01
```

* This is the position at which the character will stand when you exit the building through this door (by clicking on the door).

## struct DvdBuilDoorOnEntry

```c
uint16_t y
uint16_t x
uint16_t unk_word_00
uint16_t unk_word_01
```

* This is probably the position at which the character is considered to either enter or exit the building.

## struct DvdBuilDoorInsideEntry

```c
uint16_t y
uint16_t x
uint16_t unk_word_00
uint16_t unk_word_01
```

* This is the position at which the character will stand once inside the building.

# Example

No example yet.

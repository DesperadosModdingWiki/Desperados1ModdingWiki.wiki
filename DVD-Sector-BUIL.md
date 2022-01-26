# General

* Loading screen text: _Loading buildings_
* Contains information about buildings, doors, trapdoors etc.

# Structure

```c
struct BuilHeader
for (BuilHeader.num_buildings):
    struct Building
    for (Building.num_doors)
        struct Door
uint16_t num_special_doors
for (num_special_doors):
    struct SpecialDoor
```

## struct BuilHeader

```c
uint32_t version
uint16_t num_buildings
```

* `version` is untested.
* `num_buildings` isn't the number of buildings on the map. Instead, in this context "building" simply means an indoor space that has one or more doors connected to one another that can be used to enter and exit the building.

## struct Building

```c
uint16_t unk_word_00
uint16_t num_characters
uint16_t[num_characters] character_ids
uint16_t num_doors
```

* `unk_word_00` seems to be a bunch of boolean flags
* `unk_word_01` seems to be the number of characters in the building at the beginning of a level
* `character_ids` seems to contain some kind of running ID for each character - maybe the ID by which the character is referred to within the context of the level in question?

## struct Door

```c
uint8_t type
uint8_t unk_byte_01
uint8_t locked
uint8_t lockpickable
uint8_t unk_byte_04
uint8_t unk_byte_05
uint8_t unk_byte_06
uint8_t unk_byte_07
uint8_t unk_byte_08
uint8_t unk_byte_09
uint16_t num_outline_coords
for num_outline_coords:
    uint16_t outline_x
    uint16_t outline_y
uint16_t num_pos_coords
uint16_t front_x
uint16_t front_y
uint16_t front_z
uint16_t front_elevation_level
uint16_t on_x
uint16_t on_y
uint16_t on_z
uint16_t on_elevation_level
uint16_t in_x
uint16_t in_y
uint16_t in_z
uint16_t in_elevation_level
```

* "Front" is the position at which the character will stand when you exit the building through this door (by clicking on the door).
* "On" is probably the position at which the character is considered to either enter or exit the building.
* "In" is the position at which the character will stand once inside the building.

* `type` is 0x01 for doors and 0x02 for trapdoors, although there is one trapdoor in Fortezza that has the type 0x02. This seems to at least affect the entry animation.
* `unk_byte_01` through `unk_byte_05` are clearly boolean flags
* `unk_byte_01` seems to be 0x01 for every door in the game (level 16 is still unchecked due to technical issues I'm having)
* `unk_byte_04` seems to have something to do with locking/unlocking
* `unk_byte_05` could be about sound, because it's conveniently 0x01 for a couple of doors next to sleeping enemies in level 10
* `unk_byte_06`, `unk_byte_07`, `unk_byte_08` and `unk_byte_09` seem to be 0x00 for every door in the game

# Example

No example yet.

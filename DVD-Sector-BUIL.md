# General

* Loading screen text: _Loading buildings_
* Contains information about buildings, doors, trapdoors etc.

# Structure

```c
struct BuilSectorHeader
struct BuildingsHeader
for (BuildingsHeader.num_buildings):
    struct Building
    for (Building.num_doors)
        struct Door
struct SpecialDoorsHeader
for (SpecialDoorsHeader.num_special_doors):
    struct Door
```

## struct BuilSectorHeader

```c
uint32_t version
```

* `version`
  * Presumably the data format revision
  * Always `0x00000004`

## struct BuildingsHeader

```c
uint16_t num_buildings
```

* `num_buildings`
  * The number of indoor spaces on the map

## struct Building

```c
uint8_t unk_byte_00
uint8_t unk_Byte_01
uint16_t num_characters
uint16_t[num_characters] character_id
uint16_t num_doors
```

* `unk_byte_00`
  * Always `0x00`
* `unk_byte_01`
  * Looks like a bunch of boolean flags
* `num_characters`
  * The number of characters that spawn inside the building when the level starts
* `character_id`
  * Seems to be a unique (per level) character ID or something to that effect
* `num_doors`
  * The number of interconnected doors the building has

## struct Door

```c
uint8_t type
uint8_t unk_byte_01
uint8_t locked
uint8_t doc_can_open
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
uint16_t num_access_coords
uint16_t out_x
uint16_t out_y
uint16_t out_z
uint16_t out_elevation
uint16_t at_x
uint16_t at_y
uint16_t at_z
uint16_t at_elevation
uint16_t in_x
uint16_t in_y
uint16_t in_z
uint16_t in_elevation
uint16_t unk_word_00
if (unk_word_00 != 0xffff)
    uint8_t unk_byte_10
    uint8_t unk_byte_11
```
* `type`
  * Possible values:
    * `0x00`: Invisible door (no visible frame - can have an invisible frame, however, such as the gate in the middle of level 24)
    * `0x01`: Normal door
    * `0x02`: Trapdoor
    * `0x03`: Special door (mission checkpoint? script execution?)
  * Affects at least the character animation that is played when a playable character enters or exits the building
* `unk_byte_01`
  * `0x01` for all normal doors
* `locked`
  * Whether the door is locked or not
* `doc_can_open`
  * Whether Doc can unlock the door with his lockpick
* `unk_byte_04`
  * Could have something to do with locking
* `unk_byte_05`
* `unk_byte_06`
  * `0x00` for all normal doors
* `unk_byte_07`
  * `0x00` for all normal doors
* `unk_byte_08`
  * `0x00` for all normal doors
* `unk_byte_09`
  * `0x00` for all normal doors
* `num_outline_coords`
  * How many coordinates form the frame of the door, if any
* `num_access_coords`
  * How many "access coordinates" the door has
  * Always `0x03`
  * The first coordinate is the "out" coordinate of the door, i.e. the position at which the character will stand after exiting through the door
  * The second coordinate is the "at" coordinate of the door, i.e. probably the position at which the character is considered to have either exited or entered through the door
  * The third coordinate is the "in" coordinate of the door, i.e. the position at which the character will stand after entering through the door
* `x`, `y`, `z`, `elevation`
  * See [Coordinate System](https://github.com/DesperadosModdingWiki/Desperados1ModdingWiki/wiki/Coordinate-System)
  * `elevation` determines the elevation level at which the character will be when entering or exiting the door
* `unk_word_00`
  * 0xffff for all normal doors and trapdoors except one door in level 16 (the one in the bank that is connected to the secret passage under the statue)
* `unk_byte_10`
  * Normal doors don't have this field at all
* `unk_byte_11`
  * Normal doors don't have this field at all

## struct SpecialDoorsHeader

```c
uint16_t num_special_doors
```

* `num_special_doors`
  * The number of doors or pseudo-doors that aren't part of any building

# Research

What kinds of properties could a building have?
* Whether sound from outside is heard by characters inside the building

What kinds of properties could a door have?
* Whether the door is completely obstructed, i.e. it doesn't even show the lockpick when hovering over the door while Doc is selected
* Whether enemies can pass through the door
* Whether NPCs in general can pass through the door
* Whether horses and/or other animals can pass through the door

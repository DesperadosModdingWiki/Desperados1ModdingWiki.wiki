# General

* Loading screen text: _Loading buildings_
* Contains information about buildings, doors, trapdoors etc.

# Structure

```c
struct FileHeader
struct BuildingsHeader
for (BuildingsHeader.num_buildings):
    struct Building
    for (Building.num_doors)
        struct Door
struct SpecialDoorsHeader
for (SpecialDoorsHeader.num_special_doors):
    struct Door
```

## struct FileHeader

```c
uint32_t version
```

* `version`
  * Possible values are untested

## struct BuildingsHeader

```c
uint16_t num_buildings
```

* `num_buildings`
  * The number of indoor spaces on the map

## struct Building

```c
uint16_t unk_word_00
uint16_t num_characters
uint16_t[num_characters] character_id
uint16_t num_doors
```

* `unk_word_00` seems to be a bunch of boolean flags
* `num_characters` is the number of characters that spawn inside the building when the level starts
* `character_id` seems to contain a unique (per level) character ID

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
uint16_t num_entry_coords
for num_entry_coords:
    uint16_t x
    uint16_t y
    uint16_t z
    uint16_t elevation_level
uint16_t unk_word_00
if (unk_word_00 != 0xffff)
    uint8_t unk_byte_10
    uint8_t unk_byte_11
```
* `type`
  * Possible values:
    * 0x00: Invisible door (no frame)
    * 0x01: Normal door
    * 0x02: Trapdoor
    * 0x03: Special door (mission checkpoint? script execution?)
  * Affects at least the character animation that is played when a playable character enters or exits the building
* `unk_byte_01`
  * Unknown
  * 0x01 for all normal doors
* `locked`
  * Whether the door is locked or not
* `doc_can_open`
  * Whether Doc can unlock the door with his lockpick
* `unk_byte_04`
  * Unknown, could have something to do with locking
* `unk_byte_05`
  * Unknown
* `unk_byte_06`
  * Unknown
  * 0x00 for all normal doors
* `unk_byte_07`
  * Unknown
  * 0x00 for all normal doors
* `unk_byte_08`
  * Unknown
  * 0x00 for all normal doors
* `unk_byte_09`
  * Unknown
  * 0x00 for all normal doors
* `unk_word_00`
  * Unknown
  * 0xffff for all normal doors
* `unk_byte_10`
  * Unknown
  * Normal doors don't have this field at all
* `unk_byte_11`
  * Unknown
  * Normal doors don't have this field at all

## struct SpecialDoorsHeader

```c
uint16_t num_special_doors
```

* `num_special_doors`
  * The number of doors or pseudo-doors that aren't part of any building

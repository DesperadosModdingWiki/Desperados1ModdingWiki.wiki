# General

* Loading screen text: _Loading buildings_
* Contains information about buildings, doors, trapdoors etc.

# Structure

```c
struct FileHeader
for (FileHeader.num_buildings):
    struct Building
    for (Building.num_doors)
        struct Door
uint16_t num_special_doors
for (num_special_doors):
    struct Door
```

## struct FileHeader

* `version` is untested.
* Note that `num_buildings` isn't the number of "physical" buildings on the map, just the number of indoors spaces where characters are not visible to the outside world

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

* "Front" is the position at which the character will stand when you exit the building through this door (by clicking on the door).
* "On" is probably the position at which the character is considered to either enter or exit the building.
* "In" is the position at which the character will stand once inside the building.

* Possible values for `type`:
  * 0x00: Invisible door (no frame)
  * 0x01: Normal door
  * 0x02: Trapdoor
  * 0x03: Special door (mission checkpoint? script execution?)
* The value of `type` affects at least the character animation that is played when the door is passed through
  * There is a single trapdoor in level 13 that has a `type` of 0x01 and the animation that is played is the same as when using a regular door
* `unk_byte_01` is 0x01 for all normal doors
* `unk_byte_06`, `unk_byte_07`, `unk_byte_08` and `unk_byte_09` are 0x00 for all normal doors

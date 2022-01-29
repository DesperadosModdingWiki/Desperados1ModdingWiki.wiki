# General

* Loading screen text: _Loading materials_
* Contains information about surfaces that have a material that differs from the default
  * Can affect the noise your characters make when walking on the surface
  * Can affect the visibility of your characters when standing on the surface (brighter/darker than default)

# Structure

```c
struct MatSectorheader
for (MatSectorheader.num_sections):
    struct SectionHeader
    for (SectionHeader.num_zones):
        struct MaterialZone
```

## struct MatSectorHeader

```c
uint32_t version
uint16_t num_sections
```

* `version`
  * Always`4`
* `num_sections`
  * So far unknown what a section really is, other than a bunch of material zones
  * It looks like a "section" could actually be a layer in the editor. This would probably mean that the game engine doesn't care about the sections themselves, and it can also mean that there's more metadata in the game files that the engine doesn't care about. That could explain why there seem to be so many values that don't seem to matter or are the same for all entries, such as the unknown bytes of material entries

## struct SectionHeader

```c
uint8_t unk_byte_00
uint8_t unk_byte_01
uint16_t num_zones
```

* `unk_byte_00`
  * Often `0xff`, but not always
* `unk_byte_01`
  * Possible values:
    * `0x00`
    * `0x01`
    * `0x02`
    * `0xff`

## struct MaterialZone

```c
uint8_t material_type
uint16_t elevation
if (material_type != 0x08):
    uint8_t unk_byte_00
    uint8_t unk_byte_01
    uint8_t unk_byte_02
    uint8_t unk_byte_03
    uint8_t unk_byte_04
    uint8_t unk_byte_05
    uint8_t unk_byte_06
    uint32_t unk_dword_00
uint16_t num_outline_coords
for (num_outline_coords):
    uint16_t x
    uint16_t y
```

* `material_type`
  * Possible values:
    * `0x00`: Unknown, this is only(?) used in level 3
    * `0x01`: Wood
    * `0x03`: Grass
    * `0x05`: Water
    * `0x06`: Brush
    * `0x08`: Light
      * This can be used for both particularly bright (such as the area around a lamp in night missions) and particularly dark spots (shadows); however, those pitch-black areas in some night levels don't seem to be related to this
      * It is not yet known what fields determine whether this is a light or shadow - it could be determined by the section header
* `elevation`
  * See [Coordinate System](https://github.com/DesperadosModdingWiki/Desperados1ModdingWiki/wiki/Coordinate-System)
* `unk_byte_00`
  * Always `0x00`
* `unk_byte_01`
  * Always `0x80`
* `unk_byte_02`
  * Always `0x3f`
* `unk_byte_03`
  * Always `0x00`
* `unk_byte_04`
  * Always `0x00`
* `unk_byte_05`
  * Always `0x80`
* `unk_byte_06`
  * Always `0x3f`
* `unk_byte_07`
  * Always `0x64`
* `unk_dword_00`
  * Always `0x00000000`

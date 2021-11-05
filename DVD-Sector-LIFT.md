# General

* Loading screen text: _Loading links_
* Contains information about climb/ascend locations, such as ladders and stairs
* IDA VA (virtual address): 0x4E1920

# Structure

```c
struct DvdLiftHeader
for (DvdLiftHeader.entry_count):
    struct DvdLiftEntry
```


## struct DvdLiftHeader

```c
uint32_t version
uint16_t entry_count
```

* `version` must be `0x02`.

## struct DvdLiftEntry

```c
uint16_t                          sector_id
uint8_t                           type
uint16_t                          unk_word_01
uint16_t                          unk_word_02
uint16_t                          unk_word_03
uint16_t                          unk_word_04
if (type == 0x03):
    struct DvdLiftCoords          coords
struct DvdLiftCoord               character_coord
uint16_t                          unk_word_04
```

* `coords` is present when `type` is `0x03` (wall).
* `character_coord` is the position of the character during the climbing of a wall, ladder, staircase etc.
* OpenDeathValley docs document the size of `character_coord` as `0x06`!
* Recognized values for `type`:
```c
0x00   ?
0x01   stairs
0x02   ladder
0x03   wall
```

## struct DvdLiftCoords

```c
uint16_t   entry_count
for (entry_count):
    struct Coord
```

## struct DvdLiftCoord

```c
uint16_t   y
uint16_t   x
```

# Example

No example yet.

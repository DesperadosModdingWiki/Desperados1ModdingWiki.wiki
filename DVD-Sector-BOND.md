# General

* Loading screen text: _Loading bonds_
* Contains bonds, whatever those are - maybe patrols? Or sections of the map that are connected, e.g. the entry and exit point of a staircase or ladder?
* Contains a list of coordinates?

# Structure

```c
struct DvdBondHeader header
for (header.entry_count):
    struct DvdBondEntry entry
```

## struct DvdBondHeader

```c
uint32_t version
uint32_t entry_count
```

* `version` is always `0x02`

## struct DvdBondEntry

```c
uint16_t x1
uint16_t y1
uint16_t x2
uint16_t y2
uint16_t unk_word_00
uint16_t unk_word_01
uint16_t unk_word_02
```

# Example

No example yet.

# General

* Loading screen text: _Loading music_
* Contains the names of "Green", "Orange" and "Red" music files to be played during the level
* IDA VA (virtual address?): 0x0057FF20

# Structure

```c
struct DvdMsicHeader      header
struct DvdMsicEntryList   green_entries
struct DvdMsicEntryList   orange_entries
struct DvdMsicEntryList   red_entries
```

## struct DvdMsicHeader

```c
uint32_t   version
```

* `version` must be 0x01.

## struct DvdMsicEntryList

```c
uint16_t                              entry_count
struct DvdMsicFilename[entry_count]   entries
```

## struct DvdMsicFilename

```c
uint16_t       filename_length
char[length]   filename
```

## Example (Level_01.dvd)

```python
Container:
    version = 1
    DvdMsicEntryList = Container:
        entry_count = 1
        filenames = [
            'green01.wav'
        ]
    DvdMsicEntryList = Container:
        entry_count = 1
        filenames = [
            'orange02.wav'
        ]
    DvdMsicEntryList = Container:
        entry_count = 1
        filenames = [
            'red00.wav'
        ]
```

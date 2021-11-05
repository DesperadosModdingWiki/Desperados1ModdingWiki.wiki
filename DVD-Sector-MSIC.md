# General

* Loading screen text: _Loading music_
* Contains the names of "Green", "Orange" and "Red" music files to be played during the level
* IDA VA (virtual address?): 0x0057FF20

# Structure

```c
struct DvdMsicHeader
struct DvdMsicGreenEntries
struct DvdMsicOrangeEntries
struct DvdMsicRedEntries
```

## struct DvdMsicHeader

```c
uint32_t   version
```

* `version` must be `0x01`.

## struct DvdMsicGreenEntries

```c
uint16_t   entry_count
for (entry_count)
{
    struct DvdMsicFilename
}
```

## struct DvdMsicOrangeEntries

```c
uint16_t   entry_count
for (entry_count)
{
    struct DvdMsicFilename
}
```

## struct DvdMsicRedEntries

```c
uint16_t   entry_count
for (entry_count)
{
    struct DvdMsicFilename
}
```

## struct DvdMsicFilename

```c
uint16_t       length
char[length]   str
```

## Example (Level_01.dvd)

```python
Container:
    version = 1
    DvdMsicGreenEntries = Container:
        entry_count = 1
        filenames = [
            'green01.wav'
        ]
    DvdMsicOrangeEntries = Container:
        entry_count = 1
        filenames = [
            'orange02.wav'
        ]
    DvdMsicRedEntries = Container:
        entry_count = 1
        filenames = [
            'red00.wav'
        ]
```

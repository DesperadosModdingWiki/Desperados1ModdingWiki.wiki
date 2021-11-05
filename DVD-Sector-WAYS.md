# General

* Loading screen text: _Loading waypoints_
* Contains information about AI patrol routes

# Structure

```c
struct DvdWaysHeader 
for DvdWaysHeader.entry_count:
    uint16_t waypoint_count
    for waypoint_count:
        struct DvdWaysWaypoint
```

* It is unclear whether `waypoint_count` is `uint16_t` or `uint8_t` (marked as `short` in OpenDeathValley docs).

## struct DvdWaysHeader

```c
uint32_t   version
uint16_t   entry_count
```

* `version` must be 0x01

## struct DvdWaysWaypoint

```c
uint16_t             y
uint16_t             x
uint16_t             unkn_word_00
uint16_t             unkn_word_01
uint8_t              classname_present
uint16_t             data_size
uint8_t[data_size]   data
```

* If `classname_present` is 0x01, `data` is the name of a class that we can find in the associated `.scb` file.

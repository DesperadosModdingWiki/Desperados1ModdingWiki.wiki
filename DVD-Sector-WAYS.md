# General

* Loading screen text: _Loading waypoints_
* Contains information about AI patrol routes

# Structure

```c
struct DvdWaysHeader
for DvdWaysHeader.entry_count {
    uint8_t waypoint_count
    for waypoint_count {
        struct DvdWaysWaypoint
    }
}
```

## struct DvdWaysHeader

```c
0x00   uint32_t   version       4
0x04   uint16_t   entry_count   2
```

* `version` must be 0x0001

## strct DvdWaysWaypoint

```c
0x00   uint16_t?     y                    2
0x02   uint16_t?     x                    2
0x04   ?             _unknown_04          1
0x05   ?             _unknown_05          1
0x06   ?             _unknown_06          1
0x07   ?             _unknown_07          1
0x08   uint8_t       data_is_class_name   1
0x0a   uint16_t      data_size            2
0x0c   uint8_t[]     data                 sizeof(uint8_t) * data_size
```

* `_unknown_04` + `_unknown_05` could be a single 16-bit field according to OpenDeathValley docs
* `_unknown_06` + `_unknown_07` could be a single 16-bit field according to OpenDeathValley docs
* If `data_is_class_name` is `0x01`, `data` is the name of a class that we can find in the associated `.scb` file.

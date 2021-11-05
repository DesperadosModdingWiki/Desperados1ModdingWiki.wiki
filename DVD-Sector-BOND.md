# General

This sector contains bonds, whatever those are. Loading screen text: "Loading bonds".

Bonds could mean characters bound to patrol together.

Contains a list of coordinates?

# Structure

```c
struct DvdBondHeader
for (DvdBondHeader.entry_count) {
    struct DvdBondEntry
}
```

## struct DvdBondHeader

```c
0x00   uint32_t   version       4
0x04   uint32_t   entry_count   4
```

* `version` is untested.

## struct DvdBondEntry

```c
0x00   uint16_t?   x1            2
0x02   uint16_t?   y1            2
0x04   uint16_t?   x2            2
0x06   uint16_t?   y2            2
0x08   ?           _unknown_08   2
0x0A   ?           _unknown_0a   2
0x0C   ?           _unknown_0c   2
```

# Example

No example yet.

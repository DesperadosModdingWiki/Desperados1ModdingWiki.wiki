# General

* Loading screen text: _Loading buildings_
* This sector contains data about buildings, doors, trapdoors etc.

# Structure

```c
struct DvdBuilHeader
for (DvdBuilHeader.building_count) {
    struct DvdBuilBuildingEntry
    for (DvdBuilBuildingEntry.door_count) {
        struct DvdBuilDoorEntry
        struct DvdBuilDoorFrontEntry
        struct DvdBuilDoorOnEntry
        struct DvdBuilDoorInEntry
    }
}
uint32_t entry_count
for (entry_count) {
    struct DvdBuilUnknownEntry
}
```

## struct DvdBuilHeader

```c
0x00   uint32_t   version          4
0x04   uint16_t   building_count   2
```

## struct DvdBuilBuildingEntry

```
+0x00              : UNK_WORD_00     [WORD]
+0x02              : UNK_WORD_01     [WORD] /* NB OF SOMETHING */
+0x04              : ARRAY_NS        [WORD] * UNK_WORD_01
+0x04 + UNK_WORD_01: NB_DOOR         [WORD]
```

## struct DvdBuilDoorEntry

```
+0x00                    : UNK_BYTE_00       [BYTE] /* Type ? : 0x01 DOOR, 0x02, TRAPDOOR ? */
+0x01                    : UNK_BYTE_01       [BYTE]
+0x02                    : UNK_BYTE_02       [BYTE]
+0x03                    : UNK_BYTE_03       [BYTE]
+0x04                    : UNK_BYTE_04       [BYTE]
+0x05                    : UNK_BYTE_05       [BYTE]
+0x06                    : UNK_BYTE_06       [BYTE]
+0x07                    : UNK_BYTE_07       [BYTE]
+0x08                    : UNK_BYTE_08       [BYTE]
+0x09                    : UNK_BYTE_09       [BYTE]
+0x0A                    : NB_COORDINATE     [WORD]
+0x0C + NB_COORDINATE * 2: [Y, X]            [WORD] * NB_COORDINATE * 2
```

## struct DvdBuilDoorFrontEntry

```
+0x00 :     ID_POINTS       [WORD]
+0x02 :     Y               [WORD]
+0x04 :     X               [WORD]
+0x06 :     UNK_WORD_00     [WORD]
+0x08 :     UNK_WORD_01     [WORD]
```

## struct DvdBuilDoorOnEntry

```
+0x00 :     Y               [WORD]
+0x02 :     X               [WORD]
+0x04 :     UNK_WORD_00     [WORD]
+0x06 :     UNK_WORD_01     [WORD]
```

## struct DvdBuilDoorInsideEntry

```
+0x00 :     Y               [WORD]
+0x02 :     X               [WORD]
+0x04 :     UNK_WORD_00     [WORD]
+0x06 :     UNK_WORD_01     [WORD]
```

# Example

No example yet.

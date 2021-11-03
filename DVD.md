# AI

No information.

# BGND

Contains the minimap (RGB565 image bz2-compressed)

### Specification

```
+0x00                :     VERSION               [DWORD]
+0x00                :     SIZE_FILENAME         [WORD]
+0x02                :     FILENAME              [BYTE] * SIZE_FILENAME
+0x02 + SIZE_FILENAME:     WIDTH                 [WORD]
+0x04 + SIZE_FILENAME:     HEIGHT                [WORD]
+0x06 + SIZE_FILENAME:     TYPE_COMPRESSION      [DWORD]
+0x0A + SIZE_FILENAME:     LENGTH_COMPRESSED     [DWORD]
+0x0E + SIZE_FILENAME:     DATA_COMPRESSED       [BYTE] * LENGTH_COMPRESSED
```

The `VERSION` field must be equal to 0x04.

# BOND

Contains a list of coordinates?

### Structure

```
struct bond_header
for (bond_header.nb_entry) {
    struct bond_entries
}
```

### Specification


```
+0x00 :     VERSION      [DWORD]
+0x04 :     NB_ENTRY     [WORD]
```

### Entries

```
+0x00 :     X_1              [WORD]
+0x02 :     Y_1              [WORD]
+0x04 :     X_2              [WORD]
+0x06 :     Y_2              [WORD]
+0x08 :     UNK_DWORD_00     [WORD]
+0x0A :     UNK_DWORD_01     [WORD]
+0x0C :     UNK_DWORD_02     [WORD]
```

Version is not tested.

### Example (Level_01.dvd)

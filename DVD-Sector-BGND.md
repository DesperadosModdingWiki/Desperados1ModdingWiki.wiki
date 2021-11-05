# General

* Loading screen text: _Loading map_
* This sector contains the minimap
* The minimap is a bz2-compressed RGB565 image

# Specification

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

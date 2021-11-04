# General

...

# File List

...

# Specifications

# File header

```
+0x00: WIDTH [WORD]
+0x02: HEIGHT [WORD]
+0x04: TYPE_COMPRESSION [DWORD]
+0x08: LENGTH [DWORD]
+0x0C: DATA_Z [BYTE] * LENGTH
```

* Data are compressed with zlib

# Type

* 0x01: zlib compression, R5G6B5
* 0x02: bz2 compression, R5G6B5

# Convertion

```
red = (color >> 11 << 8) / 32
green = (((color >> 5) & 0x3F) << 8) / 64
blue = ((color & 0x1F) << 8) / 32
```

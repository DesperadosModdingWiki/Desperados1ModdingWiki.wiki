# General

* Loading screen text: _Loading map_
* Contains the minimap
* The minimap is a bz2-compressed RGB565 image

# Structure

```c
u32 version
u16 filename_length
char[filename_length] filename
u16 width
u16 height
u32 type_compression
u32 length_compressed
u8[length_compressed] compressed_data
```

* `version` must be 0x04.
* What does `type_compression` mean?

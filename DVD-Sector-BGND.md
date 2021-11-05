# General

* Loading screen text: _Loading map_
* Contains the minimap
* The minimap is a bz2-compressed RGB565 image

# Structure

```c
uint32_t version
uint16_t filename_length
char[filename_length] filename
uint16_t width
uint16_t height
uint32_t type_compression
uint32_t length_compressed
uint8_t[length_compressed] compressed_data
```

* `version` must be 0x04.
* What does `type_compression` mean?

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
uint32_t compression_type
uint32_t compressed_data_length
uint8_t[compressed_data_length] compressed_data
```

* `version` must be 0x04.

# General

* Loading screen text: _Loading map_
* Contains the minimap
* The minimap is a bz2-compressed BGR565 image

# Structure

```c
uint32_t version
uint16_t filename_len
char[filename_len] filename
uint16_t width
uint16_t height
uint32_t compression_type
uint32_t compressed_data_len
uint8_t[compressed_data_len] compressed_data
```

* `version` is always `0x04`


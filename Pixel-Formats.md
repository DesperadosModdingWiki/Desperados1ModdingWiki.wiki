# General

No information.

# RGB565 to RGB888 Conversion

```c
uint16_t rgb565_pixel;
uint8_t r8 = (rgb565_pixel >> 11 << 8) / 32;
uint8_t g8 = (((rgb565_pixel >> 5) & 0x3F) << 8) / 64;
uint8_t b8 = ((rgb565_pixel & 0x1F) << 8) / 32;
```

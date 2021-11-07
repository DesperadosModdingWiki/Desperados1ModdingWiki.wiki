# General

All(?) graphics in the game are stored in the RGB565 pixel format. This means that each pixel occupies two bytes: 5 bits for red, 6 bits for green and 5 bits for blue. The green channel has been chosen to be 6-bit because the human eye is more sensitive to shades of green than shades of red or blue.

There is no alpha (transparent) channel in RGB565 images. Instead, in Desperados, transparency is denoted by RGB565(0, 63, 0)/RGB888(0, 255, 0) as well as RGB565(0, 0, 31)/RGB888(0, 0, 255) - these two different types of transparent serve different purposes. It is so far unclear why they need to be separated, but these two colors (fully green and fully blue) are masked out (made transparent) in the [desperados_fragment shader](https://github.com/DesperadosModdingWiki/Desperados1ModdingWiki/wiki/Shaders#desperados_fragment).

# RGB565 to RGB888 Conversion

As documented in this [StackOverflow answer](https://stackoverflow.com/a/9069480):
```c
r8 = (r5 * 527 + 23) >> 6
g8 = (g6 * 259 + 33) >> 6
b8 = (b5 * 527 + 23) >> 6
```

An alternative method is documented in the OpenDeathValley docs:
```c
r8 = ((rgb565  >> 11)         << 8) / 32;
g8 = (((rgb565 >>  5) & 0x3F) << 8) / 64;
b8 = ((rgb565  >>  0) & 0x1F) << 8) / 32;
```

TODO: Compare the two methods to see which one is more accurate (or if they even are different).

# RGB888 to RGB565 Conversion

As documented in this [StackOverflow answer](https://stackoverflow.com/a/9069480):
```c
r5 = (r8 * 249 + 1014) >> 11
g6 = (g8 * 253 +  505) >> 10
b5 = (b8 * 249 + 1014) >> 11
```

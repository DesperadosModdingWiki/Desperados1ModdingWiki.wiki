# General

No information.



# RGB565 to RGB888 Conversion

## Method 1

```c
r8 = ((rgb565  >> 11)         << 8) / 32;
g8 = (((rgb565 >>  5) & 0x3F) << 8) / 64;
b8 = ((rgb565  >>  0) & 0x1F) << 8) / 32;
```

* This method is documented in the OpenDeathValley docs.

## Method 2

```c
r8 = (r5 * 527 + 23) >> 6
g8 = (g6 * 259 + 33) >> 6
b8 = (b5 * 527 + 23) >> 6
```

# RGB888 to RGB565 Conversion

```c
r5 = (r8 * 249 + 1014) >> 11
g6 = (g8 * 253 +  505) >> 10
b5 = (b8 * 249 + 1014) >> 11
```

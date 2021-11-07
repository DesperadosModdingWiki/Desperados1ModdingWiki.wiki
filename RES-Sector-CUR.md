## ‘CUR ‘

Contains all CURSOR

### Resource Header

```
+ 0x00: UNK_DWORD_00 [DWORD] /* Seems useless */
+ 0x04: TICK_COUNT_REDRAW [WORD]
+ 0x06: HIT_POINT_Y [WORD]
+ 0x08: HIT_POINT_X [WORD]
+ 0x0A: TICK_COUNT_REDRAW_PER_IMAGE [WORD] /* IF NB_ENTRY > 1 */
+ 0x0C: NB_ENTRY [DWORD]
```

Entries are image (ODVImage) stored in RAW or ZLIB format

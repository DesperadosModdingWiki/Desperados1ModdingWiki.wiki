# General

* Loading screen text: _Loading SFX_
* Contains information about special effects - FX, sounds, exclamations
* IDA VA (virtual address?): 0x57FF70

# Structure

```c
struct DvdFxbkHeader
struct DvdFxbkFxList
struct DvdFxbkSoundList
struct DvfFxbkExclamationsList
```

## struct DvdFxbkHeader

```c
uint32_t version
```

* `version` must be 0x03.

## struct DvdFxbkFxList

```c
uint16_t fx_count
uint16_t[fx_count] fx_ids
```

* ID is an entry in file `Data\Sounds\desperados.fxg`.

## struct DvdFxbkSoundList

```
uint32_t entry_count
uint32_t[entry_count] sound_ids
```

* ID is an entry in file `.\Data\Sounds\desperados.sbk`

## struct DvdFxbkExclamationList

```c
uint16_t xet_count
uint16_t[xet_count] xet_ids
uint16_t xct_count
uint16_t[xet_count] xct_ids
uint16_t xpt_count
uint16_t[xet_count] xpt_ids
```

* XET%02d.dat, XPT%02d.dat, XCT%02d.dat stored in \Data\Sounds\Expressions

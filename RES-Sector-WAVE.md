# General

This sector contains a list of paths to .wav files.

# Structure

```c
struct WaveSectorHeader header
for (header.entry_count):
    struct WaveEntry entry
```

## struct WaveSectorHeader

```c
uint32_t unk_dword_00
uint16_t entry_count
+ 0x00: UNK_DWORD_00 [DWORD]
+ 0x04: NB_ENTRY [WORD]
```

## struct WaveEntry

```c
uint16_t path_length
char[path_length] wav_path
```

# Example (expressions.res)

TODO: This example is outdated.

<details>
  <summary>Example</summary>

  ```
  00000000 53 52 45 53 00 01 00 00 33 00 00 00 57 41 56 45 SRES....3...WAVE
  00000010 00 00 00 04 01 00 00 00 0C 00 14 00 5C 44 56 49 ............\DVI
  00000020 5F 58 43 54 30 31 45 30 30 56 30 31 2E 77 61 76 _XCT01E00V01.wav
  00000030 14 00 5C 44 56 49 5F 58 43 54 30 31 45 30 31 56 ..\DVI_XCT01E01V
  ```

  * Signature Resource Type = 0x45564157
  * Index = 0x4000000 (67108864)
  * UNK_DWORD_00 = 0x01
  * Number of entry = 0x000C (12)
  * First Entry length = 0x0014 (20)
  * First Entry path = “\DVI_XCT01E00V01.wav”
  * Second Entry length = 0x0014 (20)
  * Second Entry path = “\DVI_XCT01E01V......”
</details>

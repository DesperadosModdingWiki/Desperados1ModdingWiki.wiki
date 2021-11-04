# General

Sprite/Image displayed on the screen when you win or loose a mission

# File List
* .\Game\Data\Interface\Debriefing\GameOver1.sxt
* .\Game\Data\Interface\Debriefing\GameOver2.sxt
* .\Game\Data\Interface\Debriefing\Victory.sxt

# Specifications

# File Header

```
+0x00 : WIDTH [WORD]
+0x02 : HEIGHT [WORD]
+0x04 : TYPE_COMPRESSION [DWORD]
+0x08 : LENGTH [DWORD]
+0x0C : DATA [BYTE] * LENGTH
```

# Type

* 0x01: zlib compression, R5G6B5
* 0x02: bz2 compression, R5G6B5

data here are compressed with zlib.
Data are then stored in R5G6B format.

| Extension | Description                | Link |
|-----------|----------------------------|------|
| .dvf      | sprites and animation data | DVF  |
| .cpg      | campaign configuration     | CPG  |
| .tmp      |                            |      |
| .log      | exception information      | LOG  |
| .dat      |                            |      |
| .cfg      |                            |      |
| .res      | resources                  | RES  |
| .pak      |                            | PAK  |
| .sxt      | sprite end mission         | SXT  |
| .wav      | wave sound file            |      |
| .fnt      | font                       | FNT  |
| .map      |                            | MAP  |
| .dvd      | level data                 | DVD  |
| .dvm      | level map                  | DVM  |
| .scb      | level scripts              | SCB  |
| .stf      | link to a briefing file    | STF  |
| .fxg      | Sound bank                 | FXG  |
| .sbk      | sound table                | SBK  |

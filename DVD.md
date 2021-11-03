# AI

No information.

# BGND

Contains the minimap (RGB565 image bz2-compressed)

### Specification

```
+0x00                :     VERSION               [DWORD]
+0x00                :     SIZE_FILENAME         [WORD]
+0x02                :     FILENAME              [BYTE] * SIZE_FILENAME
+0x02 + SIZE_FILENAME:     WIDTH                 [WORD]
+0x04 + SIZE_FILENAME:     HEIGHT                [WORD]
+0x06 + SIZE_FILENAME:     TYPE_COMPRESSION      [DWORD]
+0x0A + SIZE_FILENAME:     LENGTH_COMPRESSED     [DWORD]
+0x0E + SIZE_FILENAME:     DATA_COMPRESSED       [BYTE] * LENGTH_COMPRESSED
```

The `VERSION` field must be equal to 0x04.

# BOND

Contains a list of coordinates?

### Structure

```
struct bond_header
for (bond_header.nb_entry) {
    struct bond_entries
}
```

### Specification


```
+0x00 :     VERSION      [DWORD]
+0x04 :     NB_ENTRY     [WORD]
```

### Entries

```
+0x00 :     X_1              [WORD]
+0x02 :     Y_1              [WORD]
+0x04 :     X_2              [WORD]
+0x06 :     Y_2              [WORD]
+0x08 :     UNK_DWORD_00     [WORD]
+0x0A :     UNK_DWORD_01     [WORD]
+0x0C :     UNK_DWORD_02     [WORD]
```

Version is not tested.

### Example (Level_01.dvd)

# BUIL

Contains data about buildings, doors, trapdoors etc.

### Structure

```
struct BUIL_header
for (BUIL.nb_building) {
    struct BUILDING_entry
    for (BUILDING_entry.nb_door) {
        struct DOOR_entry
        struct DOOR_FRONT_entry
        struct DOOR_ON_entry
        struct DOOR_IN_entry
    }
}
word nb_entry
for (nb_entry) {
    struct unknown_entry
}
```

### Specification

### Header

```
+0x00 :     VERSION            [DWORD]
+0x04 :     NB_BUILDING        [WORD]
+0x06 :     BUILDING_ENTRY     [...]
+ ... :     NB_ENTRY           [WORD]
+ ... :     UNKNOWN_ENTRY      [...]
```

### Building Entry

```
+0x00              : UNK_WORD_00     [WORD]
+0x02              : UNK_WORD_01     [WORD] /* NB OF SOMETHING */
+0x04              : ARRAY_NS        [WORD] * UNK_WORD_01
+0x04 + UNK_WORD_01: NB_DOOR         [WORD]
```

### DOOR Entry

```
+0x00                    : UNK_BYTE_00       [BYTE] /* Type ? : 0x01 DOOR, 0x02, TRAPDOOR ? */
+0x01                    : UNK_BYTE_01       [BYTE]
+0x02                    : UNK_BYTE_02       [BYTE]
+0x03                    : UNK_BYTE_03       [BYTE]
+0x04                    : UNK_BYTE_04       [BYTE]
+0x05                    : UNK_BYTE_05       [BYTE]
+0x06                    : UNK_BYTE_06       [BYTE]
+0x07                    : UNK_BYTE_07       [BYTE]
+0x08                    : UNK_BYTE_08       [BYTE]
+0x09                    : UNK_BYTE_09       [BYTE]
+0x0A                    : NB_COORDINATE     [WORD]
+0x0C + NB_COORDINATE * 2: [Y, X]            [WORD] * NB_COORDINATE * 2
```

### DOOR FRONT Entry

```
+0x00 :     ID_POINTS       [WORD]
+0x02 :     Y               [WORD]
+0x04 :     X               [WORD]
+0x06 :     UNK_WORD_00     [WORD]
+0x08 :     UNK_WORD_01     [WORD]
```

### DOOR INSIDE Entry

```
+0x00 :     Y               [WORD]
+0x02 :     X               [WORD]
+0x04 :     UNK_WORD_00     [WORD]
+0x06 :     UNK_WORD_01     [WORD]
```

### Example (Level_01.dvd)

# CART

No information.

# DLGS

Contains dialog, objectives and debriefing text and sound.

### Structure

```
struct dlgs_header
for (dlgs_header.nb_entry) {
    struct text_wave_entries
}
struct dlgs_tricks
struct dlgs_objectives
struct dlgs_debriefing
+0x00 :     VERSION                [DWORD]
+0x04 :     INDEX_TEXT            [DWORD]
+0x08 :     INDEX_WAVE            [DWORD]
+0x0C :     NB_ENTRY              [DWORD]
+0x10 :     TEXT_WAVE_ENTRIES     [TEXT_WAVE_ENTRIES] * NB_ENTRY
```

* `VERSION` must be equal to 0x04
* `INDEX_TEXT` is an Index that you can find in `Texts.res", it's a list of text dialog
* `INDEX_WAVE` is an Index that you can find in `Texts.res", it's a list of wave file paths
* The `nb of entry` of the index inside `Texts.res` and `NB_ENTRY` must be equal!

### TEXT_WAVE_ENTRIES

```
+0x00 :     UNK_DWORD_00     [DWORD]
+0x04 :     UNK_DWORD_00     [DWORD]
+0x08 :     UNK_DWORD_00     [DWORD]
```

TODO

### "Trick"

The file is then followed by:
```
+0x00 :     INDEX        [DWORD]
+0x04 :     NB_ENTRY     [DWORD]
+0x08 :     ID           [DWORD] * NB_ENTRY
```

* Index can be found in `Texts.res`

### "Objectives"

The file is then followed by:
```
+0x00 :     INDEX        [DWORD]
+0x04 :     NB_ENTRY     [DWORD]
+0x08 :     ID           [DWORD] * NB_ENTRY
```

* Index can be found in `Texts.res`

### "Debriefing"

The file is then followed by:
```
+0x00 :     INDEX          [DWORD]
+0x04 :     NB_ENTRY       [DWORD]
+0x08 :     ID             [DWORD] * NB_ENTRY
+0xXX :     NB_ENTRY_2     [DWORD]
+0xXX :     ID_2           [DWORD] * NB_ENTRY_2
```

* Index can be found in `Texts.res`

# ELEM

### General

...
IDA VA: 0x4ACD50

### Specifications

### File Header

```
+0x00:     VERSION      [DWORD]
+0x04:     NB_ELEME     [WORD]
```

* `VERSION` must be equal to 0x1C

### Type Object

`WARNING: These values are just guesses!`
* 0x00: Character
* 0x01: Environment object (river, smoke, ...)
* 0x02: Object (Accessories, ...)

### Elem Header

```
+0x00:     TYPE     [WORD]
```

### Struct sub_492650

```
+0x00:     Struct DVFRelation     [sizeof (Struct DVFRelation)] // value = 0x1
+0x00:     Struct sub_58B8C0      [sizeof (Struct sub_58B8C0)] // value = 0x1
+0x00:     UNK_BYTE_00            [BYTE] // Related to Y coordinate
+0x00:     UNK_BYTE_01            [BYTE] // Related to X coordinate
+0x00:     UNK_BYTE_02            [BYTE] // Related to X coordinate
```

### Struct sub_58AFF0

```
+0x00:     Struct DVFRelation     [sizeof (Struct DVFRelation)]
+0x00:     Struct sub_58B8C0      [sizeof (Struct sub_58B8C0)]
```

### Struct DVFRelation

* Information for relationship with DVF file

```
+0x01                       :     LENGTH_DVF_FILENAME     [WORD]
+0x02                       :     DVF_FILENAME            [BYTE] * LENGTH_DVF_FILENAME
+0x02 + LENGTH_DVF_FILENAME :     LENGTH_OBJECT_NAME      [WORD]
+0x04 + LENGTH_DVF_FILENAME :     OBJECT_NAME             [BYTE] * LENGTH_OBJECT_NAME

if value == 0 or value == 2

    +0x04 + LENGTH_DVF_FILENAME + LENGTH_OBJECT_NAME :     ALT_PROFILE_PRESENT     [BYTE]
    
    if ALT_PROFILE_PRESENT == 1
        +0x05 + LENGTH_DVF_FILENAME + LENGTH_OBJECT_NAME :                            LENGTH_DVF_FILENAME_2    [WORD]
        +0x07 + LENGTH_DVF_FILENAME + LENGTH_OBJECT_NAME :                            UNK_BUF_NAME             [BYTE] * LENGTH_DVF_FILENAME_2
        +0x07 + LENGTH_DVF_FILENAME + LENGTH_OBJECT_NAME + LENGTH_DVF_FILENAME_2:     LENGTH_OBJECT_NAME_2     [WORD]
        +0x09 + LENGTH_DVF_FILENAME + LENGTH_OBJECT_NAME :                            UNK_2_BUF_NAME           [BYTE] * LENGTH_OBJECT_NAME_2
    end
end
```

*  If ALT_PROFILE_PRESENT is set to TRUE, it will open an altprofile DVF file

### Struct sub_58B8C0

### if value == 0x01

```
if value == 0x01
    +0x00:     UNK_WORD_00     [WORD]
    +0x02:     UNK_WORD_01     [WORD]
    +0x04:     HEIGHT          [WORD] // from top to bottom
end
```

Computed info come from the associated DVF fileinfo [[DVF_File_Format#Object|DVF object info]]:

```
POINT_X = UNK_WORD_00 + UNKNOWN0 (FROM DVF)
POINT_Y = UNK_WORD_01 + UNKNOWN1 (FROM DVF) + HEIGHT
```

### if value == 0x00

```
if value == 0x00
    +0x00: PATHFINDER_INDEX [BYTE]
    +0x01: UNK_WORD_01 [WORD] // Y TOP LEFT coordinate BOX ?
    +0x03: UNK_WORD_02 [WORD] // X TOP LEFT coordinate BOX ?
    +0x05: UNK_WORD_03 [WORD] // Y DOWN RIGHT coordinate BOX ?
    +0x07: UNK_WORD_04 [WORD] // X TOP LEFT coordinate BOX ?
    +0x09: PATHFINDER_ALTERNATE_INDEX [BYTE]
    +0x0A: UNK_WORD_05 [WORD] // Y TOP LEFT coordinate BOX ?
    +0x0C: UNK_WORD_06 [WORD] // X TOP LEFT coordinate BOX ?
    +0x0E: UNK_WORD_07 [WORD] // Y DOWN RIGHT coordinate BOX ?
    +0x10: UNK_WORD_08 [WORD] // X TOP LEFT coordinate BOX ?
    +0x12: UNK_WORD_09 [WORD]
    +0x14: UNK_WORD_10 [WORD]
    +0x16: UNK_WORD_11 [WORD]
    +0x18: UNK_WORD_12 [WORD]
    +0x1A: UNK_WORD_13 [WORD]
    +0x1C: UNK_BYTE_00 [BYTE]
    +0x1D: UNK_BYTE_01 [BYTE]
end
```

### if value == 0x02

```
if value == 0x02
TODO
end
```

### Type 0x0001 || 0x0002 ||0x0004 || 0x0005 || 0x0006

* Read method virtual address: 0x0048A7C0

```
+0x00:     Struct sub_58AFF0     [sizeof (Struct sub_58AFF0)] // value == 0x00
+0x00:     UNK_WORD_00           [WORD]
+0x00:     UNK_WORD_01           [WORD]
```

* 0x0001: John Cooper
* 0x0002: Doc Mc Coy
* 0x0003: Sam
* 0x0004: Kate O'Hara
* 0x0005: Pablo Sanchez
* 0x0006: Mia Jung

### Type 0x0007 || 0x0210 || 0x0211 || 0x0212 || 0x0213 ||0x0214 || 0x0215

* `DVElementActorAnimal`
* Read method virtual address: 0x00463E30

```
+0x00:     Struct sub_58AFF0     [sizeof (Struct sub_58AFF0)] // value == 0x00
+0x00:     LENGTH_CLASSNAME      [WORD]
+0x00:     CLASSNAME             [BYTE] * LENGTH_CLASSNAME
+0x00:     IGNORED_WORD          [WORD]
```

### Type 0x0101

* `DVElementActorNPC`
* Read method virtual address: 0x0047EAA0
* Second virtual method: 0x00438BA0

```
+0x00:     Struct sub_58AFF0     [sizeof (Struct sub_58AFF0)] // value == 0x00
+0x00:     LENGTH_CLASSNAME      [WORD]
+0x00:     CLASSNAME             [BYTE] * LENGTH_CLASSNAME
+0x00:     UNK_DWORD_00          [DWORD]
+0x00:     UNK_WORD_00           [WORD]
+0x00:     UNK_BYTE_00           [BYTE]
+0x00:     UNK_BYTE_01           [BYTE]
+0x00:     UNK_WORD_01           [WORD]
+0x00:     UNK_WORD_02           [WORD]
```

### Type 0x0102

* `DVElementActorNPC`
* Read method virtual address: 0x0047EAA0
* Second virtual method: 0x00406760

```
+0x00:     Struct sub_58AFF0     [sizeof (Struct sub_58AFF0)] // value == 0x00
+0x00:     LENGTH_CLASSNAME      [WORD]
+0x00:     CLASSNAME             [BYTE] * LENGTH_CLASSNAME
+0x00:     UNK_WORD_00           [WORD]
+0x00:     UNK_BYTE_00           [BYTE]
+0x00:     UNK_BYTE_01           [BYTE]
+0x00:     UNK_WORD_01           [WORD]
+0x00:     UNK_WORD_02           [WORD]
```

### Type 0x0201

* `DVElementActorHorse`
* Read method virtual address: 0x00467DA0

```
+0x00:     Struct sub_58AFF0     [sizeof (Struct sub_58AFF0)] // value == 0x00
+0x00:     LENGTH_CLASSNAME      [WORD]
+0x00:     CLASSNAME             [BYTE] * LENGTH_CLASSNAME
```

### Type 0x08000

* `DVElementTarget`
* Read method virtual address: 0x004A9110

```
+0x00: Struct sub_492650        [sizeof (Struct sub_492650)]
+0x00:     UNK_WORD_00          [WORD]
+0x00:     UNK_WORD_01          [WORD]
+0x00:     UNK_WORD_02          [WORD]
+0x00:     UNK_WORD_03          [WORD]
+0x00:     UNK_WORD_04          [WORD]
+0x00:     UNK_DWORD_00         [DWORD]
+0x00:     LENGTH_CLASSNAME     [WORD]
+0x00:     CLASSNAME            [BYTE] * LENGTH_CLASSNAME
```

### Type 0x1001

* `DVElementFX`
* Read method virtual address: 0x00492650

```
0x00:     Struct sub_492650
```

### Example (Level_01.dvd)

```
type = 0x1001
[+] name (DVF FileName) = Level01_Acrobate
[+] name (Object Name) = Acrobate
[+] val == 1: unk_word_00 = 0x0216
[+] val == 1: unk_word_01 = 0x0189
[+] val == 1: unk_word_02 = 0x0005
```
```
[+] unk_word_00 = 0x0001
[+] unk_word_01 = 0x0001
[+] width = 0x001E
[+] height = 0x0061
[+] unk_dword_00 = 0x000000A0
[+] unk_dword_01 = 0x00000078
```

* Y = 0x0216 + 0x000000A0 = 0x2B6
* X = 0x0189 + 0x00000078 + 0x0005 = 0x206

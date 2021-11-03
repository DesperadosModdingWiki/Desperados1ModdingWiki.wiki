# General

The DVD files contain data about a level. For every DVD file, there is a corresponding DVM, SCB, STF file with the same name.

### Specification

The file contains a list of entries.

### Type Entry

```
+ 0x00:     ENTRY_TYPE     [DWORD]
+ 0x04:     SIZE           [DWORD]
```

### Type Signature

* 0x20204941 / ‘  IA’ => AI
* 0x444E4742 / ‘DNGB’ => BGND
* 0x444E4F42 / ‘DNOB’ => BOND
* 0x4C495542 / ‘LIUB’ => BUIL
* 0x54524143 / ‘TRAC’ => CART
* 0x53474C44 / ‘SGLD’ => DLGS
* 0x4D454C45 / ‘MELE’ => ELEM
* 0x4B425846 / ‘KBXF’ => FXBK
* 0x504D554A / ‘PMUJ’ => JUMP
* 0x5446494C / ‘TFIL’ => LIFT
* 0x4B53414D / ‘KSAM’ => MASK
* 0x2054414D / ‘ TAM’ => MAT
* 0x4353494D / ‘CSIM’ => MISC
* 0x45564F4D / ‘EVOM’ => MOVE
* 0x4349534D / ‘CISM’ => MSIC
* 0x20544150 / ‘ TAP’ => PAT
* 0x50524353 / ‘PRCS’ => SCRP
* 0x54484753 / ‘THGS’ => SGHT
* 0x20444E53 / ‘ DNS’ => SND
* 0x53594157 / ‘SYAW’ => WAYS

# Sectors

## AI

No information.

## BGND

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

## BOND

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

## BUIL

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

## CART

No information.

## DLGS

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

## ELEM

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

### Type 0x0301 || 0x1101 || 0x1102 || 0x1103 || 0x1106 || 0x1105 || 0x1104 || 0x1107 || 0x1108 || 0x1109 || 0x110D || 0x110E || 0x110B || 0x110A || 0x1110 || 0x1111 || 0x1112 || 0x1113 || 0x1114 || 0x1115 || 0x1116 || 0x1117

* `DVElementObject`
* Read method virtual address: 0x004A0970

```
+0x00:     Struct sub_58AFF0     [sizeof (Struct sub_58AFF0)] // value == 0x02
+0x00:     UNK_WORD_00           [WORD]
```

### Type 0x110C

* `DVElementObject`
* Read method virtual address: 0x004A0970

```
+0x00:     Struct sub_58AFF0     [sizeof (Struct sub_58AFF0)] // value == 0x02
+0x00:     UNK_WORD_00           [WORD]
+0x00:     UNK_WORD_01           [WORD]
+0x00:     UNK_WORD_02           [WORD]
```

### extract_elm_info.rb script

Result:
```
ba => block_address
so => size_object
c_va => constructor virtual address
v_va => vtable virtual address
rd => read method virtual address
v => value (type of object)
v = 0x00000001 ; rd: 0x0048A7C0 ; ba: 0x004ACE86 ; so: 0x02D0 ; c_va: 0x0044A180 ; v_va: 0x00652648 ;
v = 0x00000002 ; rd: 0x0048A7C0 ; ba: 0x004ACEBD ; so: 0x02D4 ; c_va: 0x00453EA0 ; v_va: 0x006527E8 ;
v = 0x00000003 ; rd: 0x0048A7C0 ; ba: 0x004ACEF4 ; so: 0x02D4 ; c_va: 0x0059D350 ; v_va: 0x00654394 ;
v = 0x00000004 ; rd: 0x0048A7C0 ; ba: 0x004ACF37 ; so: 0x02D0 ; c_va: 0x0050EED0 ; v_va: 0x006539C4 ;
v = 0x00000005 ; rd: 0x0048A7C0 ; ba: 0x004ACF6E ; so: 0x02D0 ; c_va: 0x00553D90 ; v_va: 0x006540D8 ;
v = 0x00000006 ; rd: 0x0048A7C0 ; ba: 0x004ACFA5 ; so: 0x02D8 ; c_va: 0x005114C0 ; v_va: 0x00653ACC ;
v = 0x00000007 ; rd: 0x00463E30 ; ba: 0x004ACFDC ; so: 0x026C ; c_va: 0x00463830 ; v_va: 0x00652A68 ;
v = 0x00000101 ; rd: 0x0047EAA0 ; ba: 0x004AD00F ; so: 0x0AF0 ; c_va: 0x004858B0 ; v_va: 0x00653124 ;
v = 0x00000201 ; rd: 0x00467DA0 ; ba: 0x004AD094 ; so: 0x029C ; c_va: 0x00467860 ; v_va: 0x00652B20 ;
v = 0x00000102 ; rd: 0x0047EAA0 ; ba: 0x004AD0C5 ; so: 0x0878 ; c_va: 0x00485590 ; v_va: 0x00652F90 ;
v = 0x00000210 ; rd: 0x00463E30 ; ba: 0x004AD0F8 ; so: 0x026C ; c_va: 0x00463830 ; v_va: 0x00652A68 ;
v = 0x00000211 ; rd: 0x00463E30 ; ba: 0x004AD136 ; so: 0x026C ; c_va: 0x00463830 ; v_va: 0x00652A68 ;
v = 0x00000212 ; rd: 0x00463E30 ; ba: 0x004AD169 ; so: 0x026C ; c_va: 0x00463830 ; v_va: 0x00652A68 ;
v = 0x00000301 ; rd: 0x004A0970 ; ba: 0x004AD1BB ; so: 0x012C ; c_va: 0x0049A7D0 ; v_va: 0x006534C0 ;
v = 0x00000213 ; rd: 0x00463E30 ; ba: 0x004AD1EC ; so: 0x026C ; c_va: 0x00463830 ; v_va: 0x00652A68 ;
v = 0x00000214 ; rd: 0x00463E30 ; ba: 0x004AD21F ; so: 0x026C ; c_va: 0x00463830 ; v_va: 0x00652A68 ;
v = 0x00000215 ; rd: 0x00463E30 ; ba: 0x004AD252 ; so: 0x026C ; c_va: 0x00463830 ; v_va: 0x00652A68 ;
v = 0x00000800 ; rd: 0x004A9110 ; ba: 0x004AD285 ; so: 0x0148 ; c_va: 0x004A8630 ; v_va: 0x006535CC ;
v = 0x00001001 ; rd: 0x00492650 ; ba: 0x004AD2E3 ; so: 0x00B8 ; c_va: 0x00490EF0 ; v_va: 0x00653368 ;
v = 0x00001101 ; rd: 0x004A0970 ; ba: 0x004AD31D ; so: 0x01B4 ; c_va: 0x004A2D90 ; v_va: 0x00653530 ;
v = 0x00001102 ; rd: 0x004A0970 ; ba: 0x004AD362 ; so: 0x012C ; c_va: 0x0049A7D0 ; v_va: 0x006534C0 ;
v = 0x00001103 ; rd: 0x004A0970 ; ba: 0x004AD39C ; so: 0x012C ; c_va: 0x0049A7D0 ; v_va: 0x006534C0 ;
v = 0x00001106 ; rd: 0x004A0970 ; ba: 0x004AD3E7 ; so: 0x01B4 ; c_va: 0x004A2D90 ; v_va: 0x00653530 ;
v = 0x00001105 ; rd: 0x004A0970 ; ba: 0x004AD421 ; so: 0x012C ; c_va: 0x0049A7D0 ; v_va: 0x006534C0 ;
v = 0x00001104 ; rd: 0x004A0970 ; ba: 0x004AD45B ; so: 0x012C ; c_va: 0x0049A7D0 ; v_va: 0x006534C0 ;
v = 0x00001107 ; rd: 0x004A0970 ; ba: 0x004AD495 ; so: 0x01B4 ; c_va: 0x004A2D90 ; v_va: 0x00653530 ;
v = 0x00001108 ; rd: 0x004A0970 ; ba: 0x004AD4F5 ; so: 0x012C ; c_va: 0x0049A7D0 ; v_va: 0x006534C0 ;
v = 0x00001109 ; rd: 0x004A0970 ; ba: 0x004AD52F ; so: 0x01B4 ; c_va: 0x004A2D90 ; v_va: 0x00653530 ;
v = 0x0000110D ; rd: 0x004A0970 ; ba: 0x004AD569 ; so: 0x01B4 ; c_va: 0x004A2D90 ; v_va: 0x00653530 ;
v = 0x0000110E ; rd: 0x004A0970 ; ba: 0x004AD5A3 ; so: 0x01B4 ; c_va: 0x004A2D90 ; v_va: 0x00653530 ;
v = 0x0000110B ; rd: 0x004A0970 ; ba: 0x004AD5DD ; so: 0x012C ; c_va: 0x0049A7D0 ; v_va: 0x006534C0 ;
v = 0x0000110C ; rd: 0x004A0970 ; ba: 0x004AD617 ; so: 0x012C ; c_va: 0x0049A7D0 ; v_va: 0x006534C0 ;
v = 0x0000110A ; rd: 0x004A0970 ; ba: 0x004AD651 ; so: 0x01B4 ; c_va: 0x004A2D90 ; v_va: 0x00653530 ;
v = 0x00001110 ; rd: 0x004A0970 ; ba: 0x004AD68B ; so: 0x012C ; c_va: 0x0049A7D0 ; v_va: 0x006534C0 ;
v = 0x00001111 ; rd: 0x004A0970 ; ba: 0x004AD6C5 ; so: 0x012C ; c_va: 0x0049A7D0 ; v_va: 0x006534C0 ;
v = 0x00001112 ; rd: 0x004A0970 ; ba: 0x004AD6FF ; so: 0x012C ; c_va: 0x0049A7D0 ; v_va: 0x006534C0 ;
v = 0x00001113 ; rd: 0x004A0970 ; ba: 0x004AD739 ; so: 0x012C ; c_va: 0x0049A7D0 ; v_va: 0x006534C0 ;
v = 0x00001114 ; rd: 0x004A0970 ; ba: 0x004AD773 ; so: 0x012C ; c_va: 0x0049A7D0 ; v_va: 0x006534C0 ;
v = 0x00001115 ; rd: 0x004A0970 ; ba: 0x004AD7AD ; so: 0x012C ; c_va: 0x0049A7D0 ; v_va: 0x006534C0 ;
v = 0x00001116 ; rd: 0x004A0970 ; ba: 0x004AD7E7 ; so: 0x012C ; c_va: 0x0049A7D0 ; v_va: 0x006534C0 ;
```

## FXBK

Load FXs, Sounds, Exclamations files

* VA: 0x57FF70

### Specifications

```
struct file_header
struct FXs
struct Sounds
struct Exclamations
```

### File Header

```
+0x00:     VERSION     [DWORD]
```

* `VERSION` must be equal to 0x03.
* It’s followed by a list of FXs, Sounds and Exclamations to load

### struct FXs

```
+0x00:     NB_FXS     [WORD]
+0x02:     ID_FXS     [WORD] * NB_FXS
```

* ID is an entry in file `.\Data\Sounds\desperados.fxg`.

### struct Sounds

```
+0x00:     NB_SOUNDS     [DWORD]
+0x04:     ID_SOUND      [DWORD] * NB_SOUNDS
```

* ID is an entry in file `.\Data\Sounds\desperados.sbk`

### struct Exclamations

```
+0x00:     NB_XET     [WORD]
+0x02:     ID_XET     [WORD] * NB_XET
+0xXX:     NB_XCT     [WORD]
+0xXX:     ID_XCT     [WORD] * NB_XCT
+0xXX:     NB_XPT     [WORD]
+0xXX:     ID_XPT     [WORD] * NB_XPT
```

* XET%02d.dat, XPT%02d.dat, XCT%02d.dat stored in \Data\Sounds\Expressions

## JUMP

### General

Jump coordinate informations:

If you are standing on a roof or balcony of a house and you see a horse directly underneath, you can jump into the
saddle and ride away.

VA: 0x004EFF80

### Specifications

```
struct file_header
for (file_header.nb_jumps) {
    Struct JUMP
    if (JUMP.unk_dword_cc > 1) {
        for (JUMP.unk_dword_cc - 1) {
            STRUCT_INFO_ROOF_BALCONY
        }
    }
}
struct Sounds
struct Exclamations
```

### File Header

```
+0x00:     VERSION      [DWORD]
+0x04:     NB_JUMPS     [WORD]
```

* `VERSION` must be equal to 0x01.

### Struct JUMP

```
+0x00:     unk_dword_aa                 [WORD]
+0x02:     unk_dword_bb                 [WORD]
+0x04:     unk_dword_cc                 [WORD]
+0x06:     pos_y                        [WORD]
+0x08:     pos_x                        [WORD]
+0x0A:     unk_dword_ff                 [WORD]
+0x0C:     unk_dword_gg                 [WORD]
+0x0E:     unk_dword_hh                 [WORD]
+0x10:     STRUCT_INFO_ROOF_BALCONY     [] * (unk_dword_cc - 1)
+0xXX:     unk_dword_ii                 [WORD]
+0xXX:     unk_dword_jj                 [WORD]
+0xXX:     STRUCT_COORDS                []
```

### STRUCT_INFO_ROOF_BALCONY

```
+0x00:     pos_y            [WORD]
+0x02:     pos_x            [WORD]
+0x04:     unk_dword_cc     [WORD]
+0x06:     unk_dword_dd     [WORD]
+0x08:     unk_dword_ee     [WORD]
```

### STRUCT_COORDS

```
+0x00:     nb               [WORD]
+0x02:     STRUCT_COORD     [] * nb
```

### STRUCT_COORD

```
+0x00:     y     [WORD]
+0x02:     x     [WORD]
```

### Example (Level_02.dvd)

## LIFT

### General

Lift coordinate.
VA: 0x4E1920

### Specifications

### File Header

```
+0x00: VERSION [DWORD]
+0x04: NB_LIFTS [WORD]
```

* `VERSION` must be equal to 0x02.

### Struct LIFT

```
+0x00:     sector_id         [WORD]
+0x02:     type              [BYTE]
+0x03:     unk_word_01       [WORD]
+0x05:     unk_word_02       [WORD]
+0x07:     unk_word_03       [WORD]
+0x09:     unk_word_04       [WORD]
+0x0B:     STRUCT_COORDS     []
+0xXX:     StructCOORD       [0x06]
+0xXX:     unk_word_04       [WORD]
```

* STRUCT_COORDS is present when it is a wall that you can climb.
* StructCOORD is the position of the character during the climbing of wall, ladder, stair, etc ...

### type

* 0x00: ????
* 0x01: stair
* 0x02: ladder
* 0x03: wall

### STRUCT_COORDS

```
+0x00:     nb               [WORD]
+0x02:     STRUCT_COORD     [] * nb
```

### STRUCT_COORD

```
+0x00:     y     [WORD]
+0x02:     x     [WORD]
```

### Example (Level_01.dvd)

## MASK

No information.

## MAT

Defines the material for an area?

### Structure

```
struct mat_header
for (mat_header.nb_entry) {
    struct Entries_00
    for (Entries_00.nb_entry) {
        byte type
        if type == 0x08 {
            struct Entries_01_type_1
            }
        else {
            struct Entries_02_type_2
        }
    }
}
```

### Specification

```
+0x00 :     VERSION      [DWORD]
+0x04 :     NB_ENTRY     [DWORD]
```

* `VERSION` must be equal to 0x04

### Entries_00

```
+0x00 :     UNK_WORD_00     [WORD]
+0x02 :     NB_ENTRY        [WORD]
```

### Entries_01

```
+0x00 :     NS_TYPE     [BYTE]
if NS_TYPE == 0x08:
    +0x01 :     UNK_WORD_00     [WORD]
    +0x03 :     NB_COORD        [WORD]
    +0x05 :     [Y, X]          [WORD] * NB_COORD
else:
    +0x01 :     UNK_DWORD_00     [DWORD]
    +0x05 :     UNK_DWORD_01     [DWORD]
    +0x09 :     UNK_BYTE_00      [BYTE]
    +0x0A :     UNK_DWORD_02     [DWORD]
    +0x0E :     NB_COORD         [WORD]
    +0x10 :     [Y, X]           [WORD] * NB_COORD
```

## MISC

No information.

## MOVE

No information.

## MSIC

### General

Contains filename of “Quiet”, “alert”, “fight” music loop
VA: 0x0057FF20

### Specifications

```
struct file_header
List <Struct MSIC Quiet>
List <Struct MSIC Alert>
List <Struct MSIC Fight>
```

### File Header

```
+0x00:     VERSION     [DWORD]
```

* `VERSION` must be equal to 0x01.

### Struct MSIC Quiet

```
+0x00:     NB_ELEMS          [WORD]
+0x02:     PASCAL_STRING     [] * NB_ELEMS
```

### Struct MSIC Alert

```
+0x00:     NB_ELEMS          [WORD]
+0x02:     PASCAL_STRING     [] * NB_ELEMS
```

### Struct MSIC Fight

```
+0x00:     NB_ELEMS          [WORD]
+0x02:     PASCAL_STRING     [] * NB_ELEMS
```

### PASCAL_STRING

```
+0x00:     LENGTH_STR     [WORD]
+0x02:     STR            [BYTE] * LENGTH_STR
```

### Example (Level_01.dvd)

```
Container:
    version = 1
    StructMSICQuiet = Container:
        nb_elems = 1
        name = [
        'green01.wav'
        ]
    StructMSICAlert = Container:
        nb_elems = 1
        name = [
        'orange02.wav'
    ]
    StructMSICFight = Container:
        nb_elems = 1
        name = [
        'red00.wav'
    ]
```

## PAT

Patch?

## SCRP

..[[DVD_File_Format#Type_Signature|SCRP]] (script) entries in the [[DVD File Format]].
Contains scripts for a level?

### Specification

### Header

```
+0x00 :     VERSION      [DWORD]
+0x04 :     NB_ENTRY     [WORD]
```

* `VERSION` must be equal to 0x01

### Entry

Depending of the first WORD value read, entry are totally different.
If first DWORD equal 0x01:

```
+0x00 :     FIRST_WORD      [WORD] // Equal to 1 in this case
+0x02 :     UNK_WORD_01     [WORD]
+0x04 :     UNK_WORD_02     [WORD]
+0x06 :     UNK_WORD_03     [WORD]
+0x08 :     UNK_WORD_04     [WORD]
+0x0A :     UNK_BYTE_00     [BYTE]
```

If first WORD is different of 0x02:

```
+0x00 :                          FIRST_WORD / NB_COORDINATES     [WORD]
+0x02 :                          Y / X                           [(WORD, WORD)] * NB_COORDINATES
+0x02 + NB_COORDINATES * 4 :     UNK_WORD_01                     [WORD]
+0x04 + NB_COORDINATES * 4 :     UNK_WORD_02                     [WORD]
+0x06 + NB_COORDINATES * 4 :     CLASSNAME_PRESENT               [BYTE]
+0x07 + NB_COORDINATES * 4 :     CLASSNAME_LENGTH                [WORD] // If CLASSNAME_PRESENT equal to 0x01
+0x09 + NB_COORDINATES * 4 :     CLASSNAME                       [BYTE] * CLASSNAME_LENGTH
```

### Example (Level1.DVD)

```
[+] nb coordinate = 0x0006
[(920, 806), (900, 826), (922, 842), (883, 872), (846, 809), (882, 785)]
[+] unk_word_01 = 0x0000
[+] unk_word_02 = 0x0000
[+] classname_present = 0x01
[+] classename = "Zone_Boxeur_Ko_54709ec"
```

* “Zone_Boxeur_Ko” means “boxer area”.
* If we draw pink crosshair on those coordinate, they are near the boxer area.
* Looks like those coordinate are here to “delimit” script execution

## SGHT

No information.

## SND

No information.

## WAYS

### General

### Specifications

```
struct ways_header
for ways_header.nb_entry {
    short nb_waypoints
    for nb_waypoints {
        struct waypoint
    }
}
```

### Struct WAYS

```
+0x00:     VERSION      [DWORD]
+0x04:     NB_ENTRY     [WORD]
```

* `VERSION` must be equal to 0x01

### Struct waypoint

```
+0x00:     Y_COORD                [WORD]
+0x02:     X_COORD                [WORD]
+0x04:     UNK_WORD_00            [WORD]
+0x06:     UNK_WORD_01            [WORD]
+0x08:     CLASS_NAME_PRESENT     [BYTE]
+0x0A:     LENGTH_DATA            [WORD]
+0x0C:     DATA                   [BYTE] * LENGTH_DATA
```

* If CLASS_NAME_PRESENT is equal t0 0x01, DATA is a classname that we can find in the associated `.scb` file

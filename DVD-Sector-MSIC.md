# General

* Loading screen text: _Loading music_
* Contains the names of "Green", "Orange" and "Red" music files to be played during the level
* IDA VA (virtual address?): 0x0057FF20

# Structure

```
struct file_header
List <Struct MSIC Quiet>
List <Struct MSIC Alert>
List <Struct MSIC Fight>
```

## File Header

```
+0x00:     VERSION     [DWORD]
```

* `VERSION` must be equal to 0x01.

## Struct MSIC Quiet

```
+0x00:     NB_ELEMS          [WORD]
+0x02:     PASCAL_STRING     [] * NB_ELEMS
```

## Struct MSIC Alert

```
+0x00:     NB_ELEMS          [WORD]
+0x02:     PASCAL_STRING     [] * NB_ELEMS
```

## Struct MSIC Fight

```
+0x00:     NB_ELEMS          [WORD]
+0x02:     PASCAL_STRING     [] * NB_ELEMS
```

## PASCAL_STRING

```
+0x00:     LENGTH_STR     [WORD]
+0x02:     STR            [BYTE] * LENGTH_STR
```

## Example (Level_01.dvd)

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

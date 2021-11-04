Files with a `.cpg` extension are simple ini-files which describe the game's campaign as a set of levels, each having its own section:
```
[Level Name]
Key1 = Value1
Key2 = Value 2
...

[Level Name 2]
...
```

Possible keys and their meanings:

| Key | Meaning|
|--------------|-------------------------------------------------------------------------------|
| `title`      | the title of the level                                                        |
| `level`      | file name of the level (a file from .\Data\Levels without the file extension) |
| `cinematic`  | file name of a bik video which is played before the level starts              |
| `outro`      | file name of a bik video which is played after finishing the level            |
| `credits`    | file name of a bik video for the credits                                      |
| `infogrames` | file name of a bik video for the Infogrames cinematic                         |
| `spellbound` | file name of a bik video for the Spellbound cinematic                         |
| `map`        | a map? (a file from .\Data\Interfaces\Maps)                                   |
| `Xposition`  | X position on the map?                                                        |
| `Yposition`  | Y position on the map?                                                        |
## ‘TEXT’

### Resource Header

```c
+ 0x00: UNK_DWORD_00 [DWORD]
+ 0x04: NB_ENTRY [WORD]
```

Entries are in-game dialog stored in wide character string:
```c
+ 0x00: LENGTH [WORD]
+ 0x02: PATH_STR [BYTE] * LENGTH * 2
```

### Example (Texts.res)

```
00000000 53 52 45 53 00 01 00 00 6F 00 00 00 54 45 58 54 SRES....o...TEXT
00000010 00 00 00 01 01 00 00 00 22 00 4C 00 51 00 75 00 ........".L.Q.u.
00000020 27 00 65 00 73 00 74 00 2D 00 63 00 65 00 20 00 '.e.s.t.-.c.e. .
00000030 71 00 75 00 65 00 20 00 76 00 6F 00 75 00 73 00 q.u.e. .v.o.u.s.
00000040 20 00 66 00 61 00 69 00 74 00 65 00 73 00 20 00 .f.a.i.t.e.s. .
00000050 69 00 63 00 69 00 20 00 3F 00 20 i.c.i. .?.
```

* Signature Resource Type = 0x54584554
* Index = 0x1000000 (16777216)
* UNK_DWORD_00 = 0x01
* Number of entry = 0x0022 (34)
* First Entry length = 0x004C (76)
* First Entry dialog = “Qu’est-ce que vous faites ici ? C’est ma ville ! Je suis arrive le premier !”
* ... etc ...

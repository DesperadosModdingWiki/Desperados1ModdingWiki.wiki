
## ‘RDO ‘

Ressource for RADIO button img (it’s used in Sound menu option for volume choice).

### Resource Header

```
+ 0x00: UNK_DWORD_00 [DWORD] /* Seems useless */
+ 0x04: NB_ENTRY_BIT [DWORD]
```

Nb entry of image is the number of bit (max 7 bits) to 1 stored in NB_ENTRY_BIT.

```
nbentry = 0;
for (i = 0; i < 7; i++) {
    if ((1 << i) & NB_ENTRY_BIT)
        nbentry++;
}
```

Entries are image ([struct ResImage](https://github.com/DesperadosModdingWiki/Desperados1ModdingWiki/wiki/.res#struct-ResImage)) stored in RAW or ZLIB format

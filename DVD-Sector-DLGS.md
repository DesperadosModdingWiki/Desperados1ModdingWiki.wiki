# General

* Loading screen text: _Loading dialogues_
* Contains information about dialogue, objectives and debriefing text and sound.

# Structure

```c
struct DlgsHeader header
for (header.entry_count):
    struct DvdDlgsTextWaveEntries entries
struct DlgsTricks tricks
struct DlgsObjectives objectives
struct DlgsDebriefing debriefing
```

## struct DlgsHeader

```c
uint32_t version
uint32_t index_text
uint32_t index_wave
uint32_t entry_count
```

* `version` must be 0x04.
* `index_text` is an index that you can find in `Texts.res`, it's a list of text dialogues.
* `index_wave` is an index that you can find in `Texts.res`, it's a list of wave file paths.
* `entry_count` must be equal to `nb of entry` of the index inside `Texts.res`!

## struct DlgsTextWaveEntries

```c
uint32_t unk_dword_00
uint32_t unk_dword_01
uint32_t unk_dword_02
```

* OpenDeathValley docs say "TODO" here, but it looks like the meaning of the data in this struct has already been figured out.
* Three unknown double words - maybe one for tricks, one for objectives and one for debriefing?

## struct DlgsTricks

```c
uint32_t index
uint32_t entry_count
uint32_t[entry_count] ids
```

* `index` can be found in `Texts.res`.

## struct DlgsObjectives

```c
uint32_t index
uint32_t entry_count
uint32_t[entry_count] ids
```

* `index` can be found in `Texts.res`.

## struct DlgsDebriefing

```c
uint32_t index
uint32_t entry_count
uint32_t[entry_count] ids
uint32_t entry_count_2
uint32_t[entry_count_2] ids_2
```

* `index` can be found in `Texts.res`.

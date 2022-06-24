# General

The mission scripts in the game are not compiled into native code. Instead, at the start of each level the game loads `level_<id>.scb` (.scb = script binary or some such, presumably - the source files, which we don't have anymore, had the file extension .scs = script source(?)) which is a file containing symbol information and bytecode. The bytecode is executed by a relatively simple virtual machine (VM).

Random bits of information about the internals of the VM:

* The offset of the program counter (PC) seems to be `0x3c`. The program counter is a 16-bit unsigned value.
* The offset of the stack pointer (SP) could be `0x40`, but don't quote me on this just yet.

Other miscellaneous information:

* Operands that are immediate values are 32-bit
* Operands that are not immediate values are 16-bit (basically addresses)

## Opcodes

### `0x00 – Empty`

Is not allowed and will set the VM PC to `0xFFFFFFFF`.

### `0x01 – Nop`

Does nothing besides incrementing the VM PC by 1.

### `0x02 – Param op1`

Copies a function argument/volatile variable/temporary variable to field `0x0C` of the VM.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset

### `0x03 – BeginFunction op1, op2`

Allocates space for variables on the VM stack(?). Is executed upon entry to any(?) function.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Size of volatile variable(s?)
`op2`   |    2 | Size of temporary variables(s?)

### `0x04 – EndFunction`

Increments the VM PC by 1.

When executed, the following error message is printed: `VMCore::EndFunction: Operation not allowed (add a Return !!!).`

### `0x05 – Call op1`

Calls a **non-native** (bytecode) function of the current class(? what is the "current" class?).

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    4 | The (VM) address of the function to be called

### `0x06 – Return`

Presumably returns from a function without returning a value.

TODO: Research.

### `0x07 – ReturnVal`

Presumably returns from a function while also returning a value.

TODO: Research.

### `0x08 – GetParam op1, op2`

"MOV op1, op2"

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    4 | Offset

### `0x09 – SetParam op1, op2`

"MOV op2, op1"

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    4 | Offset

### `0x0A – GetReturn op1`

* Opcode: 0x0A (10)
* Nb of operands: 1
* Operand 0x01: Offset (Size: WORD)

TODO

### `0x0B – NativeParam op1`

Pushes an argument for a **native** function call onto the VM stack(?).

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset

### `0x0C – NativeCall op1`

Calls a **native** function (see [Native Functions](https://github.com/DesperadosModdingWiki/Desperados1ModdingWiki/wiki/Mission-Script-Virtual-Machine#native-functions)).

The ID indicated by the operand is used to index an array of function pointers that will yield the native function to call.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    4 | Native function ID (32-bit immediate)

<details>
  <summary>Old stuff</summary>
    This opcode will call a function stored in a table of address function at dword_6938A4. (see [[Script Function]])
    ```
    .text:00613CB3 8B 46 40 mov eax, [esi+40h] // [esi+CVMScript.VM_pc] ; Actual PC
    .text:00613CB6 8B 50 04 mov edx, [eax+4] // Operand 1
    .text:00613CB9 A1 A4 38 69 00 mov eax, dword_6938A4 // Table of function (table initialized by sub_5E3BF0: size 0x320 (800) == 200 functions!)
    .text:00613CBE 57 push edi
    .text:00613CBF 8B 7E 3C mov edi, [esi+3Ch]
    .text:00613CC2 8D 4E 48 lea ecx, [esi+48h] // [esi+CVMScript.field_48] ; Function arguments
    .text:00613CC5 FF 14 90 call dword ptr [eax+edx*4] // Operand 1 is used as an index
    ```

    ```
    CALL [Index]
    ```

</details>

### `0x0D – NativeGetReturn op1`

Saves the return value of a **native** function call.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    4 | Offset

### `0x0E – Goto op1`

Jumps to the desired (VM) address.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    4 | Address (32-bit immediate)

### `0x0F – IfNotZeroGoto op1, op2`

Jumps to address `op2` if `op1` is not zero.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    4 | Address (32-bit immediate?)

### `0x10 – IfZeroGoto op1, op2 (UNUSED)`

Jumps to address `op2` if `op1` is zero.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    4 | Address (32-bit immediate?)

### `0x11 – Affect0Integer op1, op2`

Loads the value of `op2` into `op1`.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset

### `0x12 – Affect0Float op1, op2 (UNUSED)`

Loads the value of `op2` into `op1`.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset

### `0x13 – Affect0ConstantInteger op1, op2`

Loads the value of `op2` into `op1`.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    4 | 32-bit immediate integer value

### `0x14 – Affect0ConstantFloat op1, op2`

Loads the value of `op2` into `op1`.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    4 | 32-bit immediate floating point value

### `0x15 – Affect1MinusInteger op1, op2`

Subtracts the value of `op2` from `op1`.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset

### `0x16 – Affect1MinusFloat op1, op2 (UNUSED)`

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset

### `0x17 – Affect1CastToInteger op1, op2 (UNUSED)`

Casts `op2` to integer and stores the value in `op1`.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset

### `0x18 – Affect1CastToFloat op1, op2 (UNUSED)`

Casts `op2` to float and stores the value in `op1`.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset

### `0x19 – Affect2IntegerAdd op1, op2, op3`

Adds `op2` and `op1` and stores the result in `op1`.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x1A – Affect2IntegerSub op1, op2, op3`

Subtracts `op3` from `op2` and stores the result in `op1`.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x1B – Affect2IntegerMult op1, op2, op3`

Multiplies `op2` by `op3` and stores the result in `op1`.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x1C – Affect2IntegerDiv op1, op2, op3`

Divides `op2` by `op3` and stores the result in `op1`.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x1D – Affect2FloatAdd op1, op2, op3 (UNUSED)`

Adds `op3` to `op2` and stores the result in `op1`.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x1E – Affect2FloatSub op1, op2, op3 (UNUSED)`

Subtracts `op3` from `op2` and stores the result in `op1`.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x1F – Affect2FloatMult op1, op2, op3 (UNUSED)`

Multiplies `op2` by `op3` and stores the result in `op1`.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x20 – Affect2FloatDiv op1, op2, op3 (UNUSED)`

Divides `op2` by `op3` and stores the result in `op1`.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x21 – Affect2IntegerInfEq op1, op2, op3`

Loads `op1` with the result of the boolean expression `op2 <= op3` (0 or 1).

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x22 – Affect2IntegerInf op1, op2, op3`

Loads `op1` with the result of the boolean expression `op2 < op3` (0 or 1).

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x23 – Affect2IntegerSupEq op1, op2, op3`

Loads `op1` with the result of the boolean expression `op2 >= op3` (0 or 1).

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x24 – Affect2IntegerSup op1, op2, op3`

Loads `op1` with the result of the boolean expression `op2 > op3` (0 or 1).

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x25 – Affect2IntegerNEq op1, op2, op3`

Loads `op1` with the result of the boolean expression `op2 != op3` (0 or 1).

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x26 – Affect2IntegerEq op1, op2, op3`

Loads `op1` with the result of the boolean expression `op2 == op3` (0 or 1).

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x27 – Affect2FloatInfEq op1, op2, op3 (UNUSED)`

Loads `op1` with the result of the boolean expression `op2 <= op3` (0.0f or 1.0f).

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x28 – Affect2FloatInf op1, op2, op3 (UNUSED)`

Loads `op1` with the result of the boolean expression `op2 < op3` (0.0f or 1.0f).

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x29 – Affect2FloatSupEq op1, op2, op3 (UNUSED)`

Loads `op1` with the result of the boolean expression `op2 >= op3` (0.0f or 1.0f).

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x2A – Affect2FloatSup op1, op2, op3 (UNUSED)`

Loads `op1` with the result of the boolean expression `op2 > op3` (0.0f or 1.0f).

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x2B – Affect2FloatNEq op1, op2, op3 (UNUSED)`

Loads `op1` with the result of the boolean expression `op2 != op3` (0.0f or 1.0f).

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

### `0x2C – Affect2FloatEq op1, op2, op3 (UNUSED)`

Loads `op1` with the result of the boolean expression `op2 == op3` (0.0f or 1.0f).

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   |    2 | Offset
`op2`   |    2 | Offset
`op3`   |    2 | Offset

## Operand flags

This is not yet 100 % conclusive, but it seems that the second byte of an operand is very often if not always a flag that indicates the specific type of the operand. An operand could be a class member (attribute), a volatile variable or a temporary variable, so there is a corresponding flag for each of those categories:

* `0x0000` – Unknown
* `0x4000` – Operand is a class member/attribute (class_var)
* `0x8000` – Operand is a volatile variable (vol_var)
* `0xC000` – Operand is a temporary variable (temp_var)

The full implications of these flags is not known yet, but at the very least they are used for calculating offsets. For example, if the value of an operand indicating an offset is `0x04`, the operand flag will indicate whether that offset is relative to the class section, the volatiles section or the temporaries section.

It is still unclear what the difference between volatile and temporary variables is, but it seems clear that volatile variables aren't used very often.

## Native functions

The VM can call the following native (C/C++) functions:

<details>
  <summary>Native functions</summary>

    ID (dec) | ID (hex) | Name                              | Parameters
    ---------|----------|-----------------------------------|-------------------------------------------------
       [  0] |   [0x00] | IStartDialog                      | (int dialogId)
       [  1] |   [0x01] | ISetCameraScrollTo                | (object)
       [  2] |   [0x02] | ISetCameraScrollSlowlyTo          | (object | float)
       [  3] |   [0x03] | ISetCameraJumpTo                  | (object)
       [  4] |   [0x04] | ISetZoomLevel                     | (float)
       [  5] |   [0x05] | IDisplayMap                       | (bool)
       [  6] |   [0x06] | IPrintConsole                     | (int)
       [  7] |   [0x07] | IDisplayConsole                   | ()
       [  8] |   [0x08] | IIsActorEqual                     | (object | object)
       [  9] |   [0x09] | IIsAnyCivilianDead                | ()
       [ 10] |   [0x0A] | IIsAnyEnemyDead                   | ()
       [ 11] |   [0x0B] | IGetOverallEnemyAlert             | ()
       [ 12] |   [0x0C] | IGetOverallCivilianAlert          | ()
       [ 13] |   [0x0D] | IFreezeAll                        | (bool)
       [ 14] |   [0x0E] | IInflictPain                      | (actor | int damage | bool knockOut)
       [ 15] |   [0x0F] | IGetNumberOfActorsInEngine        | ()
       [ 16] |   [0x10] | IGetActor                         | (int actorId)
       [ 17] |   [0x11] | IGetLocation                      | (int locationId)
       [ 18] |   [0x12] | IIsActorAnimation                 | (object)
       [ 19] |   [0x13] | IIsActorObject                    | (actor)
       [ 20] |   [0x14] | IIsActorCharacter                 | (actor)
       [ 21] |   [0x15] | IIsActorPC                        | (actor)
       [ 22] |   [0x16] | IIsActorNPC                       | (actor)
       [ 23] |   [0x17] | IIsActorEnemy                     | (actor)
       [ 24] |   [0x18] | IIsActorCivilian                  | (actor)
       [ 25] |   [0x19] | IIsActorAnimal                    | (actor)
       [ 26] |   [0x1A] | IIsNull                           | (object)
       [ 27] |   [0x1B] | IGetActorPosture                  | (actor)
       [ 28] |   [0x1C] | ISetActorPosture                  | (actor | int)
       [ 29] |   [0x1D] | IGetCooper                        | ()
       [ 30] |   [0x1E] | IGetSam                           | ()
       [ 31] |   [0x1F] | IGetDoc                           | ()
       [ 32] |   [0x20] | IGetKate                          | ()
       [ 33] |   [0x21] | IGetSanchez                       | ()
       [ 34] |   [0x22] | IGetMia                           | ()
       [ 35] |   [0x23] | IGetActorLocation                 | (actor)
       [ 36] |   [0x24] | ISetActorLocation                 | (actor | location)
       [ 37] |   [0x25] | IIsInside                         | (actor | location)
       [ 38] |   [0x26] | IIsInsideBuilding                 | (actor | int)
       [ 39] |   [0x27] | IGetAnyActorInside                | (location)
       [ 40] |   [0x28] | ISwitchProfile                    | (object)
       [ 41] |   [0x29] | IGetMovementStyle                 | (actor)
       [ 42] |   [0x2A] | IDeactivate                       | (actor)
       [ 43] |   [0x2B] | IActivate                         | (actor)
       [ 44] |   [0x2C] | ISetActionAvailable               | (actor | int action | bool)
       [ 45] |   [0x2D] | IIsActionAvailable                | (actor | int action)
       [ 46] |   [0x2E] | ISetPersistentProperty            | (actor | int property | int)
       [ 47] |   [0x2F] | IGetPersistentProperty            | (actor | int property)
       [ 48] |   [0x30] | ISetAIAlertStatus                 | (actor | int)
       [ 49] |   [0x31] | IGetAIAlertStatus                 | (actor)
       [ 50] |   [0x32] | ISetAIState                       | (actor | int)
       [ 51] |   [0x33] | IGetAIState                       | (actor)
       [ 52] |   [0x34] | ISetAIAttitude                    | (actor | int)
       [ 53] |   [0x35] | IGetAIAttitude                    | (actor)
       [ 54] |   [0x36] | ISetAILevel                       | (actor | int | int)
       [ 55] |   [0x37] | ISetViewCone                      | (actor | int)
       [ 56] |   [0x38] | IStareActor                       | (actor | object | bool)
       [ 57] |   [0x39] | IStareLocation                    | (actor | object | bool)
       [ 58] |   [0x3A] | IAssignPath                       | (actor | int)
       [ 59] |   [0x3B] | IAssignPost                       | (actor | location | int)
       [ 60] |   [0x3C] | ILockAI                           | (actor | bool)
       [ 61] |   [0x3D] | IUnlockAI                         | (actor)
       [ 62] |   [0x3E] | IForceBattleDecision              | (actor | int)
       [ 63] |   [0x3F] | IMakeNoise                        | (object | int)
       [ 64] |   [0x40] | IFreeze                           | (actor | bool)
       [ 65] |   [0x41] | IGetTheRider                      | (object)
       [ 66] |   [0x42] | IGetTheHorse                      | (object)
       [ 67] |   [0x43] | IIsAnimationActive                | (object)
       [ 68] |   [0x44] | ISetAnimationState                | (object | bool)
       [ 69] |   [0x45] | IIsPatchApplied                   | (int)
       [ 70] |   [0x46] | IApplyPatch                       | (int)
       [ 71] |   [0x47] | IIsHorseUsed                      | (object)
       [ 72] |   [0x48] | IStartSequenceRecording           | ()
       [ 73] |   [0x49] | IEndSequenceRecording             | ()
       [ 74] |   [0x4A] | IIncrementSequenceLevel           | ()
       [ 75] |   [0x4B] | IStart                            | ()
       [ 76] |   [0x4C] | IThanx                            | ()
       [ 77] |   [0x4D] | IThen                             | ()
       [ 78] |   [0x4E] | IRecordCameraScrollTo             | (location)
       [ 79] |   [0x4F] | IRecordCameraJumpTo               | (location)
       [ 80] |   [0x50] | IRecordSetZoom                    | (float)
       [ 81] |   [0x51] | IRecordDisplayMap                 | (bool)
       [ 82] |   [0x52] | IRecordStartBriefing              | ()
       [ 83] |   [0x53] | IRecordEndBriefing                | ()
       [ 84] |   [0x54] | IRecordActionAvailable            | (object | int | bool)
       [ 85] |   [0x55] | IRecordCharacterAvailable         | (object | bool)
       [ 86] |   [0x56] | IRecordLockCameraOn               | (object)
       [ 87] |   [0x57] | IRecordClearCameraOn              | ()
       [ 88] |   [0x58] | IRecordPlayDialog                 | (int)
       [ 89] |   [0x59] | IRecordMove                       | (object | object | int)
       [ 90] |   [0x5A] | IRecordLeaveGame                  | (object | object | int)
       [ 91] |   [0x5B] | IRecordTurnTo                     | (object | object)
       [ 92] |   [0x5C] | IRecordMountHorse                 | (object | object)
       [ 93] |   [0x5D] | IRecordDismountHorse              | (object | object)
       [ 94] |   [0x5E] | IRecordFireAt                     | (object | object)
       [ 95] |   [0x5F] | IRecordPlayAnim                   | (object | int)
       [ 96] |   [0x60] | IRecordPlayAnimLoop               | (object | int)
       [ 97] |   [0x61] | IRecordPlayAnimFreeze             | (actor | int)
       [ 98] |   [0x62] | IRecordLockAI                     | (object)
       [ 99] |   [0x63] | IRecordUnlockAI                   | ()
       [100] |   [0x64] | IRecordLockUser                   | ()
       [101] |   [0x65] | IRecordUnLockUser                 | (object)
       [102] |   [0x66] | IRecordTimer                      | (int ticks)
       [103] |   [0x67] | IRecordSeekActor                  | (object | object | int | float)
       [104] |   [0x68] | IRecordStopSeek                   | (object)
       [105] |   [0x69] | IRecordSendCustomEvent            | (object | int)
       [106] |   [0x6A] | IRecordAction                     | (object | int | int)
       [107] |   [0x6B] | IInitGlobal                       | (int | int)
       [108] |   [0x6C] | ISetGlobal                        | (int | int)
       [109] |   [0x6D] | IGetGlobal                        | (int)
       [110] |   [0x6E] | ISuspendAllSoundSources           | ()
       [111] |   [0x6F] | IResumeAllSoundSources            | ()
       [112] |   [0x70] | IGetSoundSource                   | (int)
       [113] |   [0x71] | IActivateSoundSource              | (object)
       [114] |   [0x72] | IDeactivateSoundSource            | (object)
       [115] |   [0x73] | IDestroySoundSource               | (object)
       [116] |   [0x74] | ICleanFromHisBuildingBeforeTelepor| (actor)
       [117] |   [0x75] | IAddToHisNewBuildingAfterTeleporto| (actor)
       [118] |   [0x76] | ICleanFromScriptZoneBeforeTeleport| (actor | object)
       [119] |   [0x77] | IAddToScriptZoneAfterTeleport     | (actor | object)
       [120] |   [0x78] | ILockNearestDoorForPCs            | (object | bool)
       [121] |   [0x79] | ILockNearestDoorForVillains       | (object | bool)
       [122] |   [0x7A] | ILockNearestDoorForCivilians      | (object | bool)
       [123] |   [0x7B] | IThis                             | ()
       [124] |   [0x7C] | IGetActorDirection                | (actor)
       [125] |   [0x7D] | ISetActorDirection                | (actor | int directionId)
       [126] |   [0x7E] | IStopActor                        | (actor)
       [127] |   [0x7F] | IGetDistance                      | (object | object)
       [128] |   [0x80] | IGetCurrentAction                 | (object)
       [129] |   [0x81] | IIsActorCart                      | (actor)
       [130] |   [0x82] | ISetPathWalkingStyle              | (object | int)
       [131] |   [0x83] | IRecordReplaceAnim                | (object | int | int)
       [132] |   [0x84] | IRecordRestoreAnim                | (object | int)
       [133] |   [0x85] | ISees                             | (actor | actor)
       [134] |   [0x86] | IGetActorIndex                    | (actor)
       [135] |   [0x87] | IJoinArmy                         | (object | int)
       [136] |   [0x88] | IDeclareWar                       | (object)
       [137] |   [0x89] | IGetArmy                          | (object)
       [138] |   [0x8A] | ISetSoldierSeesSoldier            | (object | object | bool)
       [139] |   [0x8B] | ISetSoldierSeesArmy               | (object | int | bool)
       [140] |   [0x8C] | ISetArmySeesSoldier               | (int | object | bool)
       [141] |   [0x8D] | ISetArmySeesArmy                  | (int | int | bool)
       [142] |   [0x8E] | IGetNumberOfVisibleSoldiers       | (object)
       [143] |   [0x8F] | IGetVisibleSoldier                | (object | int)
       [144] |   [0x90] | IGetNearestVisibleSoldier         | (object)
       [145] |   [0x91] | ICreateListOfRecentlySeenSoldierse| (object | int)
       [146] |   [0x92] | IGetNumberOfRecentlySeenSoldiersrs| ()
       [147] |   [0x93] | IGetRecentlySeenSoldier           | (int)
       [148] |   [0x94] | IGetNearestRecentlySeenSoldier    | ()
       [149] |   [0x95] | IPutSnakeOnMap                    | (object)
       [150] |   [0x96] | IPutWatchOnMap                    | (object)
       [151] |   [0x97] | IRecordTakeCorpse                 | (object | object | int)
       [152] |   [0x98] | IRecordMoveIntoBuilding           | (object | object | int)
       [153] |   [0x99] | IRecordCameraMoveTo               | (location | int speed)
       [154] |   [0x9A] | IRecordEnterBarrel                | (object | object | int)
       [155] |   [0x9B] | IRecordLeaveBarrel                | (object)
       [156] |   [0x9C] | IRecordEnterGame                  | (object | object | object | int)
       [157] |   [0x9D] | IRecordLeaveCorpse                | (object)
       [158] |   [0x9E] | ISetUltimateWillOnHorse           | (object | bool)
       [159] |   [0x9F] | ICallKnife                        | ()
       [160] |   [0xA0] | IResetAnim                        | (object)
       [161] |   [0xA1] | IRecordJumpOnHorse                | (object | object)
       [162] |   [0xA2] | IEnableHorseUseFor                | (object | bool)
       [163] |   [0xA3] | IDefineAnimalAlert                | (object | object | int)
       [164] |   [0xA4] | IRecordTieCorpse                  | (object | object | int)
       [165] |   [0xA5] | IPutActorInBuilding               | (actor | int)
       [166] |   [0xA6] | ISetBuildingActive                | (int | bool)
       [167] |   [0xA7] | IRecordStartMobileElement         | (int)
       [168] |   [0xA8] | IRecordStopMobileElement          | (int)
       [169] |   [0xA9] | ISetNearestDoorDocLockPickable    | (object | bool)
       [170] |   [0xAA] | IDisplayHint                      | (int)
       [171] |   [0xAB] | IHideHint                         | ()
       [172] |   [0xAC] | IPutActorInBarrel                 | (actor | object)
       [173] |   [0xAD] | ISetSkipData                      | (int)
       [174] |   [0xAE] | IForbidHorseForAI                 | (object | bool)
       [175] |   [0xAF] | IRecordSpeak                      | (object | int)
       [176] |   [0xB0] | IRecordFireLocation               | (object | object)
       [177] |   [0xB1] | IRand                             | (int)
       [178] |   [0xB2] | IResetPatch                       | (int)
       [179] |   [0xB3] | IPrototypeFilterEvent             | (object | object | int)
       [180] |   [0xB4] | IAddSentence                      | (int)
       [181] |   [0xB5] | IDoneSentence                     | (int)
       [182] |   [0xB6] | IChooseVictoryDefeatText          | (int)
       [183] |   [0xB7] | IEnableViewCone                   | (object)
       [184] |   [0xB8] | ISetPCAsUnwantedFor               | (object | object)
       [185] |   [0xB9] | ISpecialAutorisation              | (object | bool | object)
       [186] |   [0xBA] | IRecordSpeakPC                    | (object | int)
       [187] |   [0xBB] | ISelectPC                         | (int)
       [188] |   [0xBC] | ISetBuildingAsTrainWaggon         | (int | int)
       [189] |   [0xBD] | IRecordSeekActorCustomEvent       | (object | object | int | float | object | int)
       [190] |   [0xBE] | IActivateDoorMouseSector          | (bool | object)
       [191] |   [0xBF] | IGetOutlineDisplay                | ()
       [192] |   [0xC0] | ISetOutlineDisplay                | (bool)
       [193] |   [0xC1] | ICustomizeMinimapDisplay          | (actor | int)
       [194] |   [0xC2] | IGetDoorStateForPC                | (object)
       [195] |   [0xC3] | IRecordLeaveGameDirectionnal      | (object | int | int)
       [196] |   [0xC4] | ISetCorpseExistsInBuilding        | (object)
       [197] |   [0xC5] | IForceCheckVictory                | ()
       [198] |   [0xC6] | IForceEmergencyBoxForMotionAreaa  | (object)
       [199] |   [0xC7] | ISetUserInputPossibleForHorse     | (object | bool)

</details>

* TODO: Figure out why the functions start with a capital `I` - usually identifiers named like this are names of interface classes
  * This could be potentially useful information

## Opcodes in .SCB file

This is how bytecode is stored in the compiled script files.

```c
byte    opcode
byte[8] operands
byte    padding
```

The last 3 bytes are always `00 00 7e`, except in the case of opcode `0x14` they are almost always `80 3f 7e` (other possible values: `c8 41 7e`, `f0 41 7e`, `99 3e 7e`, `a0 41 7e`) - why?

## Opcodes in game memory

This is how bytecode is stored in the game memory. Notice that this is different from the way it is stored in an SCB file!

```
+ 0x00: OPCODE [DWORD]
+ 0x04: OPERANDS [QWORD]
```

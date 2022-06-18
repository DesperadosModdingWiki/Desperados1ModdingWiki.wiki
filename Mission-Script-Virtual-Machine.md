# General

IDA func: sub_618050

## Opcodes

### 0x00 – `Empty`

Is not allowed and will set the VM PC to `0xFFFFFFFF`.

### 0x01 – `Nop`

Does nothing besides incrementing the VM PC by 1.

### 0x02 – `Param op1`

Copies a function argument/volatile variable/temporary variable to field `0x0C` of the VM.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   | 4    | Offset

### 0x03 – `BeginFunction op1, op2`

Allocates space for variables on the VM stack(?). Is executed upon entry to any(?) function.

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   | 4    | Size of volatile variable(s?)
`op2`   | 4    | Size of temporary variables(s?

### 0x04 – `EndFunction`

Increments the VM PC by 1.

When executed, the following error message is printed: `VMCore::EndFunction: Operation not allowed (add a Return !!!).`

### 0x05 – `Call op1`

Calls a **non-native** (bytecode) function of the current class(? what is the "current" class?).

Operand | Size | Description
--------|------|----------------------------------------------
`op1`   | 4    | The (VM) address of the function to be called

### 0x06 – `Return`

Presumably returns from a function without returning a value.

TODO: Research.

### 0x07 – `ReturnVal`

Presumably returns from a function while also returning a value.

TODO: Research.

### 0x08 – `GetParam op1, op2`

What exactly this opcode does is uncertain, but it seems to load `op1` with the value of `op2` (`MOV op1, op2`).

Operand | Size  | Description
--------|-------|----------------------------------------------
`op1`   | WORD  | Offset
`op2`   | DWORD | Offset

### 0x09 – `SetParam op1, op2`

* Opcode: 0x09 (9)
* Nb of operands: 2
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: DWORD)

```
MOV op2, op1
```

### 0x0A – `GetReturn op1`

* Opcode: 0x0A (10)
* Nb of operands: 1
* Operand 0x01: Displacement (Size: WORD)

TODO

### 0x0B – `NativeParam op1`

* Opcode: 0x0B (11)
* Nb of operands: 1
* Operand 0x01: Displacement (Size: WORD)

Push argument for external CALL

```
PUSH op1
```

### 0x0C – `NativeCall op1`

Calls a **native** function.

* `op1`: The ID of the native function (see [Native Functions](https://github.com/DesperadosModdingWiki/Desperados1ModdingWiki/wiki/Mission-Script-Virtual-Machine#native-functions)). The ID is used to index an array of function pointers that will yield the native function to call.

* Opcode: 0x0C (12)
* Nb of operands: 0x01
* Operand 0x01: Index (Size: Immediate32)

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
</details>

```
CALL [Index]
```

### 0x0D – `NativeGetReturn op1`

* Opcode: 0x0D (13)
* Nb of operands: 1
* Operand 0x01: Displacement (Size: WORD)

Save return value from external function called before

### 0x0E – `Goto op1`

* Opcode: 0x0E (14)
* Nb of operands: 1
* Operand 0x01: Address (Size: DWORD)

Jmp to desired address

```
JMP Imm32
```

### 0x0F – `IfNotZeroGoto op1, op2`

* Opcode: 0x0F (15)
* Nb of operands: 2
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Address (Size: DWORD)

Conditional jump if value is TRUE.

```
TEST op1, op1 ; JZ Imm32
```

### 0x10 – `IfZeroGoto op1, op2`

* Opcode: 0x10 (16)
* Nb of operands: 2
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Address (Size: DWORD)

Conditional jump if value is FALSE.

```
TEST op1, op1 ; JNZ Imm32
```

### 0x11 – `Affect0Integer op1, op2`

* Opcode: 0x11 (17)
* Nb of operands: 2
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)

mov from op2 to op1

```
mov op1, op2
```

### 0x12 – `Affect0Float op1, op2`

* Opcode: 0x12 (18)
* Nb of operands: 2
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)

mov from op2 to op1

```
mov op1, op2
```

TODO: check why same as 0x11

### 0x13 – `Affect0ConstantInteger op1, op2`

* Opcode: 0x13 (19)
* Nb of operands: 2
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Immediate (Size: DWORD)

mov Immediate to op1

```
mov op1, Imm32
```

### 0x14 – `Affect0ConstantFloat op1, op2`

* Opcode: 0x14 (20)
* Nb of operands: 2
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Immediate (Size: DWORD)

mov Immediate to op1

```
mov op1, Imm32
```

TODO: check why same as 0x13

### 0x15 – `Affect1MinusInteger op1, op2`

* Opcode: 0x15 (21)
* Nb of operands: 2
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)

```
sub op1, op2
```

### 0x16 – `Affect1MinusFloat op1, op2`

* Opcode: 0x16 (22)
* Nb of operands: 2
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)

```
sub (float)op1, (float)op2
```

### 0x17 – `Affect1CastToInteger op1, op2`

* Opcode: 0x17 (23)
* Nb of operands: 2
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)

```
mov (float)op1, (float)op2
```

### 0x18 – `Affect1CastToFloat op1, op2`

* Opcode: 0x18 (24)
* Nb of operands: 2
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)

```
mov (float)op1, (double)op2
```

### 0x19 – `Affect2IntegerAdd op1, op2, op3`

* Opcode: 0x19 (25)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov op1, (op2 + op3)
```

### 0x1A – `Affect2IntegerSub op1, op2, op3`

* Opcode: 0x1A (26)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov op1, (op2 - op3)
```

### 0x1B – `Affect2IntegerMult op1, op2, op3`

* Opcode: 0x1B (27)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov op1, (op2 * op3)
```

### 0x1C – `Affect2IntegerDiv op1, op2, op3`

* Opcode: 0x1C (28)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov op1, (op2 / op3).. code-block:: text
```

### 0x1D – `Affect2FloatAdd op1, op2, op3`

* Opcode: 0x1D (29)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov (float)op1, ((float)op2 + (float)op3)
```

### 0x1E – `Affect2FloatSub op1, op2, op3`

* Opcode: 0x1E (30)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov (float)op1, ((float)op2 - (float)op3)
```

### 0x1F – `Affect2FloatMult op1, op2, op3`

* Opcode: 0x1F (31)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov (float)op1, ((float)op2 * (float)op3)
```

### 0x20 – `Affect2FloatDiv op1, op2, op3`

* Opcode: 0x20 (32)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov (float)op1, ((float)op2 / (float)op3)
```

### 0x21 – `Affect2IntegerInfEq op1, op2, op3`

* Opcode: 0x21 (33)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov op1, (op2 <= op3)
```

### 0x22 – `Affect2IntegerInf op1, op2, op3`

* Opcode: 0x22 (34)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov op1, (op2 < op3)
```

### 0x23 – `Affect2IntegerSupEq op1, op2, op3`

* Opcode: 0x23 (35)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov op1, (op2 >= op3)
```

## 0x24 – `Affect2IntegerSup op1, op2, op3`

* Opcode: 0x24 (36)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov op1, (op2 > op3)
```

## 0x25 – `Affect2IntegerNEq op1, op2, op3`

* Opcode: 0x25 (37)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov op1, (op2 != op3)
```

## 0x26 – `Affect2IntegerEq op1, op2, op3`

* Opcode: 0x26 (38)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov op1, (op2 == op3)
```

## 0x27 – `Affect2FloatInfEq op1, op2, op3`

* Opcode: 0x27 (39)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov (float)op1, ((float)op2 > (double)op3)
```

## 0x28 – `Affect2FloatInf op1, op2, op3`

* Opcode: 0x28 (40)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov (float)op1, ((float)op2 >= (double)op3)
```

## 0x29 – `Affect2FloatSupEq op1, op2, op3`

* Opcode: 0x29 (41)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov (float)op1, ((float)op2 < (double)op3)
```

## 0x2A – `Affect2FloatSup op1, op2, op3`

* Opcode: 0x2A (42)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov (float)op1, ((float)op2 <= (double)op3)
```

## 0x2B – `Affect2FloatNEq op1, op2, op3`

* Opcode: 0x2B (43)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov (float)op1, ((float)op2 == (double)op3)
```

## 0x2C – `Affect2FloatEq op1, op2, op3`

* Opcode: 0x2C (44)
* Nb of operands: 3
* Operand 0x01: Displacement (Size: WORD)
* Operand 0x02: Displacement (Size: WORD)
* Operand 0x03: Displacement (Size: WORD)

```
mov (float)op1, ((float)op2 != (double)op3)
```

## Operand flags

Not much is known about this at this point, but the operands can have some kind of additional flag(s) associated with them:
```
0x0000: UNKNOWN            (?)
0x4000: CLASS ATTRIBUTES   (class_var)
0x8000: VOLATILE VARIABLE  (vol_var)
0xC000: TEMPORARY VARIABLE (temp_var)
```

Presumably class attributes are class member variables and temporary variables are local variables, but what are volatile variables? Or could it be that temporary variables are function parameters and volatile variables are local variables? To be researched.

## Native functions

The VM can call the following native (C/C++) functions:

<details>
  <summary>Native functions</summary>

    [  0] [0x00] ISetCameraJumpTo
    [  1] [0x01] ISetCameraScrollSlowlyTo
    [  2] [0x02] ISetCameraScrollTo
    [  3] [0x03] IStartDialog
    [  4] [0x04] IDisplayConsole
    [  5] [0x05] IPrintConsole
    [  6] [0x06] IDisplayMap
    [  7] [0x07] ISetZoomLevel
    [  8] [0x08] IGetOverallEnemyAlert
    [  9] [0x09] IIsAnyEnemyDead
    [ 10] [0x0A] IIsAnyCivilianDead
    [ 11] [0x0B] IIsActorEqual
    [ 12] [0x0C] IGetNumberOfActorsInEngine
    [ 13] [0x0D] IInflictPain
    [ 14] [0x0E] IFreezeAll
    [ 15] [0x0F] IGetOverallCivilianAlert
    [ 16] [0x10] IIsActorObject
    [ 17] [0x11] IIsActorAnimation
    [ 18] [0x12] IGetLocation
    [ 19] [0x13] IGetActor
    [ 20] [0x14] IIsActorEnemy
    [ 21] [0x15] IIsActorNPC
    [ 22] [0x16] IIsActorPC
    [ 23] [0x17] IIsActorCharacter
    [ 24] [0x18] IGetActorPosture
    [ 25] [0x19] IIsNull
    [ 26] [0x1A] IIsActorAnimal
    [ 27] [0x1B] IIsActorCivilian
    [ 28] [0x1C] IGetDoc
    [ 29] [0x1D] IGetSam
    [ 30] [0x1E] IGetCooper
    [ 31] [0x1F] ISetActorPosture
    [ 32] [0x20] IGetKate;
    [ 33] [0x21] IGetSanchez;
    [ 34] [0x22] IGetMia;
    [ 35] [0x23] IGetActorLocation;
    [ 36] [0x24] ISetActorLocation;
    [ 37] [0x25] IIsInside;
    [ 38] [0x26] IIsInsideBuilding;
    [ 39] [0x27] IGetAnyActorInside;
    [ 40] [0x28] ISwitchProfile;
    [ 41] [0x29] IGetMovementStyle;
    [ 42] [0x2A] IDeactivate;
    [ 43] [0x2B] IActivate;
    [ 44] [0x2C] ISetActionAvailable;
    [ 45] [0x2D] IIsActionAvailable;
    [ 46] [0x2E] ISetPersistentProperty;
    [ 47] [0x2F] IGetPersistentProperty;
    [ 48] [0x30] ISetAIAlertStatus;
    [ 49] [0x31] IGetAIAlertStatus;
    [ 50] [0x32] ISetAIState;
    [ 51] [0x33] IGetAIState;
    [ 52] [0x34] ISetAIAttitude;
    [ 53] [0x35] IGetAIAttitude;
    [ 54] [0x36] ISetAILevel;
    [ 55] [0x37] ISetViewCone;
    [ 56] [0x38] IStareActor;
    [ 57] [0x39] IStareLocation;
    [ 58] [0x3A] IAssignPath;
    [ 59] [0x3B] IAssignPost;
    [ 60] [0x3C] ILockAI;
    [ 61] [0x3D] IUnlockAI;
    [ 62] [0x3E] IForceBattleDecision;
    [ 63] [0x3F] IMakeNoise;
    [ 64] [0x40] IFreeze;
    [ 65] [0x41] IGetTheRider;
    [ 66] [0x42] IGetTheHorse;
    [ 67] [0x43] IIsAnimationActive;
    [ 68] [0x44] ISetAnimationState;
    [ 69] [0x45] IIsPatchApplied;
    [ 70] [0x46] IApplyPatch;
    [ 71] [0x47] IIsHorseUsed;
    [ 72] [0x48] IStartSequenceRecording;
    [ 73] [0x49] IEndSequenceRecording;
    [ 74] [0x4A] IIncrementSequenceLevel;
    [ 75] [0x4B] IStart;
    [ 76] [0x4C] IThanx;
    [ 77] [0x4D] IThen;
    [ 78] [0x4E] IRecordCameraScrollTo;
    [ 79] [0x4F] IRecordCameraJumpTo;
    [ 80] [0x50] IRecordSetZoom;
    [ 81] [0x51] IRecordDisplayMap;
    [ 82] [0x52] IRecordStartBriefing;
    [ 83] [0x53] IRecordEndBriefing;
    [ 84] [0x54] IRecordActionAvailable;
    [ 85] [0x55] IRecordCharacterAvailable;
    [ 86] [0x56] IRecordLockCameraOn;
    [ 87] [0x57] IRecordClearCameraLock;
    [ 88] [0x58] IRecordPlayDialog;
    [ 89] [0x59] IRecordMove;
    [ 90] [0x5A] IRecordLeaveGame;
    [ 91] [0x5B] IRecordTurnTo;
    [ 92] [0x5C] IRecordMountHorse;
    [ 93] [0x5D] IRecordDismountHorse;
    [ 94] [0x5E] IRecordFireAt;
    [ 95] [0x5F] IRecordPlayAnim;
    [ 96] [0x60] IRecordPlayAnimLoop;
    [ 97] [0x61] IRecordPlayAnimFreeze;
    [ 98] [0x62] IRecordLockAI;
    [ 99] [0x63] IRecordUnlockAI;
    [100] [0x64] IRecordLockUser;
    [101] [0x65] IRecordUnLockUser;
    [102] [0x66] IRecordTimer;
    [103] [0x67] IRecordSeekActor;
    [104] [0x68] IRecordStopSeek;
    [105] [0x69] IRecordSendCustomEvent;
    [106] [0x6A] IRecordAction;
    [107] [0x6B] IInitGlobal;
    [108] [0x6C] ISetGlobal;
    [109] [0x6D] IGetGlobal;
    [110] [0x6E] ISuspendAllSoundSources;
    [111] [0x6F] IResumeAllSoundSources;
    [112] [0x70] IGetSoundSource;
    [113] [0x71] IActivateSoundSource;
    [114] [0x72] IDeactivateSoundSource;
    [115] [0x73] IDestroySoundSource;
    [116] [0x74] ICleanFromHisBuildingBeforeTeleport;
    [117] [0x75] IAddToHisNewBuildingAfterTeleport;
    [118] [0x76] ICleanFromScriptZoneBeforeTeleport;
    [119] [0x77] IAddToScriptZoneAfterTeleport;
    [120] [0x78] ILockNearestDoorForPCs;
    [121] [0x79] ILockNearestDoorForVillains;
    [122] [0x7A] ILockNearestDoorForCivilians;
    [123] [0x7B] IThis;
    [124] [0x7C] IGetActorDirection;
    [125] [0x7D] ISetActorDirection;
    [126] [0x7E] IStopActor;
    [127] [0x7F] IGetDistance;
    [128] [0x80] IGetCurrentAction;
    [129] [0x81] IIsActorCart;
    [130] [0x82] ISetPathWalkingStyle;
    [131] [0x83] IRecordReplaceAnim;
    [132] [0x84] IRecordRestoreAnim;
    [133] [0x85] ISees;
    [134] [0x86] IGetActorIndex;
    [135] [0x87] IJoinArmy;
    [136] [0x88] IDeclareWar;
    [137] [0x89] IGetArmy;
    [138] [0x8A] ISetSoldierSeesSoldier;
    [139] [0x8B] ISetSoldierSeesArmy;
    [140] [0x8C] ISetArmySeesSoldier;
    [141] [0x8D] ISetArmySeesArmy;
    [142] [0x8E] IGetNumberOfVisibleSoldiers;
    [143] [0x8F] IGetVisibleSoldier;
    [144] [0x90] IGetNearestVisibleSoldier;
    [145] [0x91] ICreateListOfRecentlySeenSoldiers;
    [146] [0x92] IGetNumberOfRecentlySeenSoldiers;
    [147] [0x93] IGetRecentlySeenSoldier;
    [148] [0x94] IGetNearestRecentlySeenSoldier;
    [149] [0x95] IPutSnakeOnMap;
    [150] [0x96] IPutWatchOnMap;
    [151] [0x97] IRecordTakeCorpse;
    [152] [0x98] IRecordMoveIntoBuilding;
    [153] [0x99] IRecordCameraMoveTo;
    [154] [0x9A] IRecordEnterBarrel;
    [155] [0x9B] IRecordLeaveBarrel;
    [156] [0x9C] IRecordEnterGame;
    [157] [0x9D] IRecordLeaveCorpse;
    [158] [0x9E] ISetUltimateWillOnHorse;
    [159] [0x9F] ICallKnife;
    [160] [0xA0] IResetAnim;
    [161] [0xA1] IRecordJumpOnHorse;
    [162] [0xA2] IEnableHorseUseFor;
    [163] [0xA3] IDefineAnimalAlert;
    [164] [0xA4] IRecordTieCorpse;
    [165] [0xA5] IPutActorInBulding;
    [166] [0xA6] ISetBuildingActive;
    [167] [0xA7] IRecordStartMobileElement;
    [168] [0xA8] IRecordStopMobileElement;
    [169] [0xA9] ISetNearestDoorDocLockPickable;
    [170] [0xAA] IDisplayHint;
    [171] [0xAB] IHideHint;
    [172] [0xAC] IPutActorInBarrel;
    [173] [0xAD] ISetSkipData;
    [174] [0xAE] IForbidHorseForAI;
    [175] [0xAF] IRecordSpeak;
    [176] [0xB0] IRecordFireLocation;
    [177] [0xB1] IRand;
    [178] [0xB2] IResetPatch;
    [179] [0xB3] IPrototypeFilterEvent;
    [180] [0xB4] IAddSentence;
    [181] [0xB5] IDoneSentence;
    [182] [0xB6] IChooseVictoryDefeatText;
    [183] [0xB7] IEnableViewCone;
    [184] [0xB8] ISetPCAsUnwantedFor;
    [185] [0xB9] ISpecialAutorisation;
    [186] [0xBA] IRecordSpeakPC;
    [187] [0xBB] ISelectPC;
    [188] [0xBC] ISetBuildingAsTrainWaggon;
    [189] [0xBD] IRecordSeekActorCustomEvent;
    [190] [0xBE] IActivateDoorMouseSector;
    [191] [0xBF] IGetOutlineDisplay;
    [192] [0xC0] ISetOutlineDisplay;
    [193] [0xC1] ICustomizeMinimapDisplay;
    [194] [0xC2] IGetDoorStateForPC;
    [195] [0xC3] IRecordLeaveGameDirectionnal;
    [196] [0xC4] ISetCorpseExistsInBuilding;
    [197] [0xC5] IForceCheckVictory;
    [198] [0xC6] IForceEmergencyBoxForMotionArea;
    [199] [0xC7] ISetUserInputPossibleForHorse;

</details>

* TODO: Figure out why the functions start with a capital `I` - usually identifiers named like this are names of interface classes
  * This could be potentially useful information

## Opcodes in game memory

This is how bytecode is stored in the game memory. Notice that this is different from the way it is stored in an SCB file!

```
+ 0x00: OPCODE [DWORD]
+ 0x04: OPERANDS [QWORD]
```

---
type: "fonction IDA"
adresse: "0x141C4EBD0"
cheat_engine: "Project76Profile.exe+1C4EBD0"
categorie: "Technique et tests"
reglages: 18
explique: "Non"
---
# sub\_141C4EBD0

- IDA : `0x141C4EBD0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+1C4EBD0`
- Catégorie supposée : Technique et tests

## Réglages lus

- `iDetachedObjSamples:PAPYRUS`
- `iDistanceEventSamples:PAPYRUS`
- `iFunctionMsgsSamples:PAPYRUS`
- `iLOSEventSamples:PAPYRUS`
- `iMaxDetachedObj:PAPYRUS`
- `iMaxDistanceEvent:PAPYRUS`
- `iMaxFunctionMsgs:PAPYRUS`
- `iMaxLOSEvent:PAPYRUS`
- `iMaxPageMemory:PAPYRUS`
- `iMaxPersist:PAPYRUS`
- `iMaxRunningStacks:PAPYRUS`
- `iMaxSuspendedStacks:PAPYRUS`
- `iMaxTimers:PAPYRUS`
- `iPageMemorySamples:PAPYRUS`
- `iPersistSamples:PAPYRUS`
- `iRunningStacksSamples:PAPYRUS`
- `iSuspendedStacksSamples:PAPYRUS`
- [[iTimersSamples|iTimersSamples:PAPYRUS]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(_DWORD *)(a1 + 316) = ((__int64 (__fastcall *)(_DWORD, int, int, _DWORD, int))s00F5EA2)( v21, v19, v20, iTimersSamples, -16711936);
```

Valeurs des réglages dans l’exe :

- [[iTimersSamples]] = 100

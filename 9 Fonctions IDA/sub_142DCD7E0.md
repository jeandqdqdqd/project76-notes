---
type: "fonction IDA"
adresse: "0x142DCD7E0"
cheat_engine: "Project76Profile.exe+2DCD7E0"
categorie: "PNJ et IA"
reglages: 2
explique: "Non"
---
# sub\_142DCD7E0

- IDA : `0x142DCD7E0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2DCD7E0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatCoverWaitCheckLOSTime]]
- [[fCombatCoverWaitRetryTime]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( v7 >= *(float *)(a1 + 28) || v7 >= fCombatCoverWaitCheckLOSTime && (dword_14892C73C - *(float *)(*(_QWORD *)(*(_QWORD *)(*(_QWORD *)(*(_QWORD *)(*((_QWORD *)NtCurrentTeb()->ThreadLocalStoragePointer + TlsIndex) + 1328LL) + 360LL) + 112LL) + 80LL) + 72LL)) < (v7 - fCombatCoverWaitCheckLOSTime) ) {
if ( (*(_DWORD *)(v15 + 464) & 0x3C000) == 0x10000 ) *(float *)(a1 + 28) = (fCombatCoverWaitRetryTime + dword_14892C73C) - *(float *)(a1 + 24);
```

Valeurs des réglages dans l’exe :

- [[fCombatCoverWaitCheckLOSTime]] = 2
- [[fCombatCoverWaitRetryTime]] = 0.25

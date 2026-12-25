---
type: "fonction IDA"
adresse: "0x142CE0AA0"
cheat_engine: "Project76Profile.exe+2CE0AA0"
categorie: "PNJ et IA"
reglages: 4
explique: "Non"
---
# sub\_142CE0AA0

- IDA : `0x142CE0AA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2CE0AA0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatAnticipateTime]]
- [[fCombatFallbackDistanceMax]]
- `fCombatFallbackMaxAngle`
- `fCombatFallbackWaitTimeMin`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v22 = *(float *)(*(_QWORD *)(*(_QWORD *)(*(_QWORD *)(*(_QWORD *)(*((_QWORD *)NtCurrentTeb()->ThreadLocalStoragePointer + TlsIndex) + 1328LL) + 360LL) + 112LL) + 88LL) + 448LL) + fCombatFallbackDistanceMax;
```

Valeurs des réglages dans l’exe :

- [[fCombatFallbackDistanceMax]] = 256

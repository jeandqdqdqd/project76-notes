---
type: "fonction IDA"
adresse: "0x142BBADB0"
cheat_engine: "Project76Profile.exe+2BBADB0"
categorie: "PNJ et IA"
reglages: 3
explique: "Non"
---
# sub\_142BBADB0

- IDA : `0x142BBADB0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2BBADB0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatCoverEnterDistanceMin]]
- `fCombatCoverEnterDistanceSpeedMultMax`
- [[fCombatCoverEnterDistanceSpeedMultMin]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( (*(_DWORD *)(v4 + 464) & 0x3800u) - 4096 > 0x1800 ) v10 = fCombatCoverEnterDistanceSpeedMultMin;
v11 = fmaxf( (*(float (__fastcall **)(__int64))(*(_QWORD *)(v4 + 352) + 64LL))(v4 + 352) * v10, fCombatCoverEnterDistanceMin);
```

Valeurs des réglages dans l’exe :

- [[fCombatCoverEnterDistanceSpeedMultMin]] = 0.33
- [[fCombatCoverEnterDistanceMin]] = 32

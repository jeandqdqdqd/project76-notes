---
type: "fonction IDA"
adresse: "0x1418EADC0"
cheat_engine: "Project76Profile.exe+18EADC0"
categorie: "Combat"
reglages: 2
explique: "Non"
---
# sub\_1418EADC0

- IDA : `0x1418EADC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+18EADC0`
- Catégorie supposée : Combat

## Réglages lus

- [[fCombatPathingPreferredAreaCostMult]]
- [[fCombatPathingTeleportCost]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( (*(_DWORD *)(*(_QWORD *)(*(_QWORD *)(a1 + 568) + 424LL) + 420LL) & 0xE0000000) == 0x80000000 ) v15 = fCombatPathingTeleportCost;
```

Valeurs des réglages dans l’exe :

- [[fCombatPathingTeleportCost]] = 384

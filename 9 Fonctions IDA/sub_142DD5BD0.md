---
type: "fonction IDA"
adresse: "0x142DD5BD0"
cheat_engine: "Project76Profile.exe+2DD5BD0"
categorie: "Combat"
reglages: 2
explique: "Non"
---
# sub\_142DD5BD0

- IDA : `0x142DD5BD0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2DD5BD0`
- Catégorie supposée : Combat

## Réglages lus

- [[fCombatPathingPreferredAreaCostMult]]
- [[fCombatPathingTeleportCost]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( (*(_DWORD *)(v15 + 420) & 0xE0000000) == 0x80000000 ) v16 = fCombatPathingTeleportCost;
```

Valeurs des réglages dans l’exe :

- [[fCombatPathingTeleportCost]] = 384

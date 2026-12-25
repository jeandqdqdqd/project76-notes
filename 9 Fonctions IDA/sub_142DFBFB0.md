---
type: "fonction IDA"
adresse: "0x142DFBFB0"
cheat_engine: "Project76Profile.exe+2DFBFB0"
categorie: "Combat"
reglages: 2
explique: "Non"
---
# sub\_142DFBFB0

- IDA : `0x142DFBFB0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2DFBFB0`
- Catégorie supposée : Combat

## Réglages lus

- [[fCombatPathingPreferredAreaCostMult]]
- [[fCombatPathingPreferredAreaExitCost]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( (*(_BYTE *)(a3 + 39) & 4) != 0 ) v10 = v10 * fCombatPathingPreferredAreaCostMult;
v10 = v10 + fCombatPathingPreferredAreaExitCost;
```

Valeurs des réglages dans l’exe :

- [[fCombatPathingPreferredAreaCostMult]] = 0.5
- [[fCombatPathingPreferredAreaExitCost]] = 256

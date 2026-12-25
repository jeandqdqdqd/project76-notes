---
type: "fonction IDA"
adresse: "0x142C9BFC0"
cheat_engine: "Project76Profile.exe+2C9BFC0"
categorie: "PNJ et IA"
reglages: 7
explique: "Non"
---
# sub\_142C9BFC0

- IDA : `0x142C9BFC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2C9BFC0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatMaximumProjectileRange]]
- [[fCombatMaximumRange]]
- [[fCombatProjectileGrenadeMaxRangeMult]]
- [[fCombatProjectileMaxRangeMult]]
- [[fCombatRangedDistance]]
- `fCombatRangedMinimumRange`
- [[fCombatRangeSize]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( (v33 - 3) <= 1 ) *((_DWORD *)a3 + 1) = fCombatMaximumRange;
v38 = (*(_DWORD *)(v7 + 336) & 0x7F0000) == 0x20000 ? fCombatProjectileGrenadeMaxRangeMult : fCombatProjectileMaxRangeMult;
LABEL_104: *a3 = fminf(fmaxf(v39 - fCombatRangeSize, 0.0), v43);
```

Valeurs des réglages dans l’exe :

- [[fCombatMaximumRange]] = 6400
- [[fCombatProjectileGrenadeMaxRangeMult]] = 1
- [[fCombatProjectileMaxRangeMult]] = 0.9
- [[fCombatRangeSize]] = 256

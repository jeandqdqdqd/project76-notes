---
type: "fonction IDA"
adresse: "0x1418AFCB0"
cheat_engine: "Project76Profile.exe+18AFCB0"
categorie: "Déplacement des PNJ"
reglages: 2
explique: "Non"
---
# sub\_1418AFCB0

- IDA : `0x1418AFCB0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+18AFCB0`
- Catégorie supposée : Déplacement des PNJ

## Réglages lus

- [[fDistanceModForInteriorCompanionWarping|fDistanceModForInteriorCompanionWarping:Pathfinding]]
- `fPercentOfPathToJumpForCompanionWarping:Pathfinding`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( s006EC90(a3) != 0 ) v14 = v14 + ((1.0 - v14) * fDistanceModForInteriorCompanionWarping);
```

Valeurs des réglages dans l’exe :

- [[fDistanceModForInteriorCompanionWarping]] = 0.5

---
type: "fonction IDA"
adresse: "0x142AD1FA0"
cheat_engine: "Project76Profile.exe+2AD1FA0"
categorie: "Déplacement des PNJ"
reglages: 3
explique: "Non"
---
# sub\_142AD1FA0

- IDA : `0x142AD1FA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2AD1FA0`
- Catégorie supposée : Déplacement des PNJ

## Réglages lus

- `bWarpOnConsecutiveFailures:Pathfinding`
- `fMinFailureDistance:Pathfinding`
- [[iWarpMaxPathFailureCount|iWarpMaxPathFailureCount:Pathfinding]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( ++*(_DWORD *)(a1 + 168) >= iWarpMaxPathFailureCount || *(_BYTE *)(a1 + 180) != 0 ) {
```

Valeurs des réglages dans l’exe :

- [[iWarpMaxPathFailureCount]] = 3

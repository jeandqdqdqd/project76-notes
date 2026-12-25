---
type: "fonction IDA"
adresse: "0x142DAADE0"
cheat_engine: "Project76Profile.exe+2DAADE0"
categorie: "PNJ et IA"
reglages: 1
explique: "Non"
---
# sub\_142DAADE0

- IDA : `0x142DAADE0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2DAADE0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatSearchLocationLOSGoalHeuristic]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( *(_WORD *)(v6 + 52) == 0xFFFF ) LODWORD(v7) = fCombatSearchLocationLOSGoalHeuristic;
```

Valeurs des réglages dans l’exe :

- [[fCombatSearchLocationLOSGoalHeuristic]] = 1536

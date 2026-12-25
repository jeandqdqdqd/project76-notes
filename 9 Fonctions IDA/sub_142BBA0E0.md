---
type: "fonction IDA"
adresse: "0x142BBA0E0"
cheat_engine: "Project76Profile.exe+2BBA0E0"
categorie: "PNJ et IA"
reglages: 3
explique: "Non"
---
# sub\_142BBA0E0

- IDA : `0x142BBA0E0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2BBA0E0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatCoverGoalHeuristicCoverRankMult]]
- [[fCombatCoverGoalHeuristicOutsideRangeMult]]
- [[fCombatCoverGoalHeuristicOutsideRangePenalty]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v4 = (fCombatCoverGoalHeuristicOutsideRangeMult * v5) + fCombatCoverGoalHeuristicOutsideRangePenalty;
v4 = v4 + ((6 - v14) * fCombatCoverGoalHeuristicCoverRankMult);
```

Valeurs des réglages dans l’exe :

- [[fCombatCoverGoalHeuristicOutsideRangeMult]] = 2
- [[fCombatCoverGoalHeuristicOutsideRangePenalty]] = 1024
- [[fCombatCoverGoalHeuristicCoverRankMult]] = 32

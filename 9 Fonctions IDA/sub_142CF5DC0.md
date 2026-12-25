---
type: "fonction IDA"
adresse: "0x142CF5DC0"
cheat_engine: "Project76Profile.exe+2CF5DC0"
categorie: "PNJ et IA"
reglages: 3
explique: "Non"
---
# sub\_142CF5DC0

- IDA : `0x142CF5DC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2CF5DC0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatFindAttackLocationGoalHeuristicOutsideRangeMult]]
- [[fCombatFindAttackLocationGoalHeuristicOutsideRangePenalty]]
- [[fCombatPathingPreferredAreaCostMult]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
else v13 = (v12 * fCombatFindAttackLocationGoalHeuristicOutsideRangeMult) + fCombatFindAttackLocationGoalHeuristicOutsideRangePenalty;
```

Valeurs des réglages dans l’exe :

- [[fCombatFindAttackLocationGoalHeuristicOutsideRangeMult]] = 2
- [[fCombatFindAttackLocationGoalHeuristicOutsideRangePenalty]] = 1024

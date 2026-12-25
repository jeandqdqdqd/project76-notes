---
type: "fonction IDA"
adresse: "0x142CF7FC0"
cheat_engine: "Project76Profile.exe+2CF7FC0"
categorie: "PNJ et IA"
reglages: 2
explique: "Non"
---
# sub\_142CF7FC0

- IDA : `0x142CF7FC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2CF7FC0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatFindAttackLocationGoalHeuristicOutsideRangeMult]]
- [[fCombatFindAttackLocationGoalHeuristicOutsideRangePenalty]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v8 = (v7 * fCombatFindAttackLocationGoalHeuristicOutsideRangeMult) + fCombatFindAttackLocationGoalHeuristicOutsideRangePenalty;
```

Valeurs des réglages dans l’exe :

- [[fCombatFindAttackLocationGoalHeuristicOutsideRangeMult]] = 2
- [[fCombatFindAttackLocationGoalHeuristicOutsideRangePenalty]] = 1024

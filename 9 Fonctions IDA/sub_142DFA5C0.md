---
type: "fonction IDA"
adresse: "0x142DFA5C0"
cheat_engine: "Project76Profile.exe+2DFA5C0"
categorie: "Combat"
reglages: 2
explique: "Non"
---
# sub\_142DFA5C0

- IDA : `0x142DFA5C0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2DFA5C0`
- Catégorie supposée : Combat

## Réglages lus

- [[fCombatPathingLocationCenterOffsetMult]]
- `fCombatPathingUpdatePathCostMult`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v10 = ((v10 - v31) * fCombatPathingLocationCenterOffsetMult) + v31;
v11 = ((v11 - *((float *)&v31 + 1)) * fCombatPathingLocationCenterOffsetMult) + *((float *)&v31 + 1);
v12 = ((v12 - v32) * fCombatPathingLocationCenterOffsetMult) + v32;
```

Valeurs des réglages dans l’exe :

- [[fCombatPathingLocationCenterOffsetMult]] = 0.02

---
type: "fonction IDA"
adresse: "0x142ACDD20"
cheat_engine: "Project76Profile.exe+2ACDD20"
categorie: "Déplacement des PNJ"
reglages: 3
explique: "Non"
---
# sub\_142ACDD20

- IDA : `0x142ACDD20` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2ACDD20`
- Catégorie supposée : Déplacement des PNJ

## Réglages lus

- [[fSprintAccelerationMult|fSprintAccelerationMult:Pathfinding]]
- `fSprintAngleToPathThreshold:Pathfinding`
- [[fSprintDistToPathThresholdRadiusMult|fSprintDistToPathThresholdRadiusMult:Pathfinding]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v23 = (v22 * fSprintDistToPathThresholdRadiusMult) * (v22 * fSprintDistToPathThresholdRadiusMult);
*(float *)(result + 236) = fSprintAccelerationMult * v26;
```

Valeurs des réglages dans l’exe :

- [[fSprintDistToPathThresholdRadiusMult]] = 0.5
- [[fSprintAccelerationMult]] = 10

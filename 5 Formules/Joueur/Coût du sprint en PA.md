---
type: "formule"
role: "PA perdus en sprintant."
calcul: "(fSprintActionPointsWeightMult × Poids + fSprintActionPointsWeightBase) × Secondes × (fSprintActionPointsEndMult × Endurance + fSprintActionPointsEndBase) × fSprintActionPointsDrainMult"
categorie: "Joueur"
certitude: "lu dans le code"
---
# Coût du sprint en PA

Système : [[Joueur]] · Catégorie : [[Formules - Joueur]]

PA perdus en sprintant.

```text
(fSprintActionPointsWeightMult × Poids + fSprintActionPointsWeightBase) × Secondes × (fSprintActionPointsEndMult × Endurance + fSprintActionPointsEndBase) × fSprintActionPointsDrainMult
```

- Exemple : Poids = 100, Secondes = 1, Endurance = 10
- Résultat : **9,35**
- Certitude : lu dans le code
- Fonction : [[sub_141585EA0]]
- Cheat Engine : `Project76Profile.exe+1585EA0`
- Appelée par : [[sub_14291CAC0]]

## Réglages utilisés

- [[fSprintActionPointsWeightMult]] = 0
- [[fSprintActionPointsWeightBase]] = 1
- [[fSprintActionPointsEndMult]] = -0,02
- [[fSprintActionPointsEndBase]] = 1,05
- [[fSprintActionPointsDrainMult]] = 11

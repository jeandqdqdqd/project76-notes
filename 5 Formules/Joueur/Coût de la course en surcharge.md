---
type: "formule"
role: "PA perdus en courant trop chargé."
calcul: "(fEncumberedRunningActionPointsWeightMult × Poids + fEncumberedRunningActionPointsWeightBase) × Secondes × (fEncumberedRunningActionPointsEndMult × Endurance + fEncumberedRunningActionPointsEndBase) × fEncumberedRunningActionPointsDrainMult"
categorie: "Joueur"
certitude: "lu dans le code"
---
# Coût de la course en surcharge

Système : [[Joueur]] · Catégorie : [[Formules - Joueur]]

PA perdus en courant trop chargé.

```text
(fEncumberedRunningActionPointsWeightMult × Poids + fEncumberedRunningActionPointsWeightBase) × Secondes × (fEncumberedRunningActionPointsEndMult × Endurance + fEncumberedRunningActionPointsEndBase) × fEncumberedRunningActionPointsDrainMult
```

- Exemple : Poids = 100, Secondes = 1, Endurance = 10
- Résultat : **3,0**
- Certitude : lu dans le code
- Fonction : [[sub_141585EF0]]
- Cheat Engine : `Project76Profile.exe+1585EF0`
- Appelée par : [[sub_14291CAC0]]

## Réglages utilisés

- [[fEncumberedRunningActionPointsWeightMult]] = 0
- [[fEncumberedRunningActionPointsWeightBase]] = 1
- [[fEncumberedRunningActionPointsEndMult]] = 0
- [[fEncumberedRunningActionPointsEndBase]] = 1
- [[fEncumberedRunningActionPointsDrainMult]] = 3

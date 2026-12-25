---
type: "formule"
role: "Facteur de vitesse : 1 sans poids, le minimum à pleine charge."
calcul: "(1 - (MAX(MIN(fMoveWeightMax ; Poids) ; fMoveWeightMin) - fMoveWeightMin) ÷ (fMoveWeightMax - fMoveWeightMin)) × (1 - fMoveWeightFactorSpeedPercentageMin) + fMoveWeightFactorSpeedPercentageMin"
categorie: "Déplacements"
certitude: "lu dans le code"
---
# Ralentissement selon le poids

Système : [[Déplacements et téléportation]] · Catégorie : [[Formules - Déplacements]]

Facteur de vitesse : 1 sans poids, le minimum à pleine charge.

```text
(1 - (MAX(MIN(fMoveWeightMax ; Poids) ; fMoveWeightMin) - fMoveWeightMin) ÷ (fMoveWeightMax - fMoveWeightMin)) × (1 - fMoveWeightFactorSpeedPercentageMin) + fMoveWeightFactorSpeedPercentageMin
```

- Exemple : Poids = 30
- Résultat : **0,8**
- Certitude : lu dans le code
- Fonction : [[sub_141584FF0]]
- Cheat Engine : `Project76Profile.exe+1584FF0`
- Appelée par : [[sub_14291DC30]]

## Réglages utilisés

- [[fMoveWeightMax]] = 60
- [[fMoveWeightMin]] = 0
- [[fMoveWeightFactorSpeedPercentageMin]] = 0,6

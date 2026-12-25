---
type: "formule"
role: "Course multipliée par fMoveSprintMult."
calcul: "fMoveSprintMult × (1 - (MIN(fMoveWeightMax ; Poids) + fMoveWeightMin) ÷ (fMoveWeightMax - fMoveWeightMin) × fMoveEncumEffect) × fMoveCharRunBase × MIN(Vitesse pourcent ; fMoveSpeedMultMax) × 0,01"
categorie: "Déplacements"
certitude: "lu dans le code"
---
# Vitesse de sprint

Système : [[Déplacements et téléportation]] · Catégorie : [[Formules - Déplacements]]

Course multipliée par fMoveSprintMult.

```text
fMoveSprintMult × (1 - (MIN(fMoveWeightMax ; Poids) + fMoveWeightMin) ÷ (fMoveWeightMax - fMoveWeightMin) × fMoveEncumEffect) × fMoveCharRunBase × MIN(Vitesse pourcent ; fMoveSpeedMultMax) × 0,01
```

- Exemple : Poids = 30, Vitesse pourcent = 100
- Résultat : **408,85**
- Certitude : lu dans le code
- Fonction : [[sub_141585100]]
- Cheat Engine : `Project76Profile.exe+1585100`
- Appelée par : [[sub_1412033A0]]

## Réglages utilisés

- [[fMoveSprintMult]] = 1,3
- [[fMoveWeightMax]] = 60
- [[fMoveWeightMin]] = 0
- [[fMoveEncumEffect]] = 0,3
- [[fMoveCharRunBase]] = 370
- [[fMoveSpeedMultMax]] = 120

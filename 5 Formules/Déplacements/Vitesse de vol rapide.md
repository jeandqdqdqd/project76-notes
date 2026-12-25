---
type: "formule"
role: "Course multipliée pour les créatures volantes."
calcul: "fMoveFlyRunMult × (1 - (MIN(fMoveWeightMax ; Poids) + fMoveWeightMin) ÷ (fMoveWeightMax - fMoveWeightMin) × fMoveEncumEffect) × fMoveCharRunBase × MIN(Vitesse pourcent ; fMoveSpeedMultMax) × 0,01"
categorie: "Déplacements"
certitude: "lu dans le code"
---
# Vitesse de vol rapide

Système : [[Déplacements et téléportation]] · Catégorie : [[Formules - Déplacements]]

Course multipliée pour les créatures volantes.

```text
fMoveFlyRunMult × (1 - (MIN(fMoveWeightMax ; Poids) + fMoveWeightMin) ÷ (fMoveWeightMax - fMoveWeightMin) × fMoveEncumEffect) × fMoveCharRunBase × MIN(Vitesse pourcent ; fMoveSpeedMultMax) × 0,01
```

- Exemple : Poids = 0, Vitesse pourcent = 100
- Résultat : **12950,0**
- Certitude : lu dans le code
- Fonction : [[sub_141585280]]
- Cheat Engine : `Project76Profile.exe+1585280`
- Appelée par : `sub_1428E7410`

## Réglages utilisés

- [[fMoveFlyRunMult]] = 35
- [[fMoveWeightMax]] = 60
- [[fMoveWeightMin]] = 0
- [[fMoveEncumEffect]] = 0,3
- [[fMoveCharRunBase]] = 370
- [[fMoveSpeedMultMax]] = 120

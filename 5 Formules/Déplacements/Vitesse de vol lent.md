---
type: "formule"
role: "Marche multipliée pour les créatures volantes."
calcul: "fMoveFlyWalkMult × MAX((1 - (MIN(fMoveWeightMax ; Poids) + fMoveWeightMin) ÷ (fMoveWeightMax - fMoveWeightMin) × fMoveEncumEffect) × fMoveCharWalkBase × MIN(Vitesse pourcent ; fMoveSpeedMultMax) × 0,01 ; 0)"
categorie: "Déplacements"
certitude: "lu dans le code"
---
# Vitesse de vol lent

Système : [[Déplacements et téléportation]] · Catégorie : [[Formules - Déplacements]]

Marche multipliée pour les créatures volantes.

```text
fMoveFlyWalkMult × MAX((1 - (MIN(fMoveWeightMax ; Poids) + fMoveWeightMin) ÷ (fMoveWeightMax - fMoveWeightMin) × fMoveEncumEffect) × fMoveCharWalkBase × MIN(Vitesse pourcent ; fMoveSpeedMultMax) × 0,01 ; 0)
```

- Exemple : Poids = 0, Vitesse pourcent = 100
- Résultat : **2000,0**
- Certitude : lu dans le code
- Fonction : [[sub_1415851D0]]
- Cheat Engine : `Project76Profile.exe+15851D0`
- Appelée par : `sub_1428E7390`

## Réglages utilisés

- [[fMoveFlyWalkMult]] = 20
- [[fMoveWeightMax]] = 60
- [[fMoveWeightMin]] = 0
- [[fMoveEncumEffect]] = 0,3
- [[fMoveCharWalkBase]] = 100
- [[fMoveSpeedMultMax]] = 120

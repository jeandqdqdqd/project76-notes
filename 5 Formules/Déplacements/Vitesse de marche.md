---
type: "formule"
role: "Vitesse de base réduite par le poids, puis multipliée par la vitesse du personnage."
calcul: "MAX((1 - (MIN(fMoveWeightMax ; Poids) + fMoveWeightMin) ÷ (fMoveWeightMax - fMoveWeightMin) × fMoveEncumEffect) × fMoveCharWalkBase × MIN(Vitesse pourcent ; fMoveSpeedMultMax) × 0,01 ; 0)"
categorie: "Déplacements"
certitude: "lu dans le code"
---
# Vitesse de marche

Système : [[Déplacements et téléportation]] · Catégorie : [[Formules - Déplacements]]

Vitesse de base réduite par le poids, puis multipliée par la vitesse du personnage.

```text
MAX((1 - (MIN(fMoveWeightMax ; Poids) + fMoveWeightMin) ÷ (fMoveWeightMax - fMoveWeightMin) × fMoveEncumEffect) × fMoveCharWalkBase × MIN(Vitesse pourcent ; fMoveSpeedMultMax) × 0,01 ; 0)
```

- Exemple : Poids = 30, Vitesse pourcent = 100
- Résultat : **85,0**
- Certitude : lu dans le code
- Fonction : [[sub_141585050]]
- Cheat Engine : `Project76Profile.exe+1585050`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fMoveWeightMax]] = 60
- [[fMoveWeightMin]] = 0
- [[fMoveEncumEffect]] = 0,3
- [[fMoveCharWalkBase]] = 100
- [[fMoveSpeedMultMax]] = 120

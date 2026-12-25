---
type: "formule"
role: "Au-delà de ce poids porté, le jeu applique la pénalité de vitesse."
calcul: "Capacité × fCarryWeightToCapacitySpeedPenaltyRatio"
categorie: "Déplacements"
certitude: "lu dans le code"
---
# Seuil du ralentissement en surcharge

Système : [[Déplacements et téléportation]] · Catégorie : [[Formules - Déplacements]]

Au-delà de ce poids porté, le jeu applique la pénalité de vitesse.

```text
Capacité × fCarryWeightToCapacitySpeedPenaltyRatio
```

- Exemple : Capacité = 200
- Résultat : **800,0**
- Certitude : lu dans le code
- Fonction : [[sub_14188B480]]
- Cheat Engine : `Project76Profile.exe+188B480`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fCarryWeightToCapacitySpeedPenaltyRatio]] = 4

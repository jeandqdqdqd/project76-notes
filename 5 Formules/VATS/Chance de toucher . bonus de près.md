---
type: "formule"
role: "S'ajoute au terme distance. Plus l'arme est précise, plus le bonus va loin."
calcul: "fVATSChanceConeDistanceBonus × MIN(MAX(1 - Distance ÷ ((1 - MIN(MAX(Cône degrés ÷ fVATSChanceConeDistanceMaxDegrees ; 0) ; 1)) × fVATSChanceConeDistanceMult + fVATSChanceConeDistanceOffset) ; 0) ; 1)"
categorie: "VATS"
certitude: "noms supposés"
aliases: ["Chance de toucher : bonus de près"]
---
# Chance de toucher : bonus de près

Système : [[VATS]] · Catégorie : [[Formules - VATS]]

S'ajoute au terme distance. Plus l'arme est précise, plus le bonus va loin.

```text
fVATSChanceConeDistanceBonus × MIN(MAX(1 - Distance ÷ ((1 - MIN(MAX(Cône degrés ÷ fVATSChanceConeDistanceMaxDegrees ; 0) ; 1)) × fVATSChanceConeDistanceMult + fVATSChanceConeDistanceOffset) ; 0) ; 1)
```

- Exemple : Distance = 200, Cône degrés = 5
- Résultat : **0,5333**
- Certitude : noms supposés
- Fonction : [[sub_141579320]]
- Cheat Engine : `Project76Profile.exe+1579320`
- Appelée par : [[sub_142417430]]

## Réglages utilisés

- [[fVATSChanceConeDistanceBonus]] = 0,8
- [[fVATSChanceConeDistanceMaxDegrees]] = 20
- [[fVATSChanceConeDistanceMult]] = 400
- [[fVATSChanceConeDistanceOffset]] = 300

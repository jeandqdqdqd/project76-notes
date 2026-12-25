---
type: "formule"
role: "Baisse avec la distance, sans descendre sous le minimum."
calcul: "MAX(1 - Distance ÷ (fVATSChanceWeaponDistanceMultiplier × Portée arme) ; fVATSChanceDistanceTermMin)"
categorie: "VATS"
certitude: "lu dans le code"
aliases: ["Chance de toucher : terme distance"]
---
# Chance de toucher : terme distance

Système : [[VATS]] · Catégorie : [[Formules - VATS]]

Baisse avec la distance, sans descendre sous le minimum.

```text
MAX(1 - Distance ÷ (fVATSChanceWeaponDistanceMultiplier × Portée arme) ; fVATSChanceDistanceTermMin)
```

- Exemple : Distance = 1000, Portée arme = 2000
- Résultat : **0,6**
- Certitude : lu dans le code
- Fonction : [[sub_141579320]]
- Cheat Engine : `Project76Profile.exe+1579320`
- Appelée par : [[sub_142417430]]

## Réglages utilisés

- [[fVATSChanceWeaponDistanceMultiplier]] = 1,25
- [[fVATSChanceDistanceTermMin]] = 0,05

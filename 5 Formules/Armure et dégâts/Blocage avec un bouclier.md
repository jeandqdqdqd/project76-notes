---
type: "formule"
role: "Même principe que « Blocage avec une arme », avec les réglages du bouclier."
calcul: "((fArmorRatingMax - fArmorRatingBase) × Compétence × 0,01 + fArmorRatingBase + Bonus) × Valeur × fShieldScalingFactor + fShieldBaseFactor"
categorie: "Armure et dégâts"
certitude: "noms supposés"
---
# Blocage avec un bouclier

Système : [[Combat et armes]] · Catégorie : [[Formules - Armure et dégâts]]

Même principe que « Blocage avec une arme », avec les réglages du bouclier.

```text
((fArmorRatingMax - fArmorRatingBase) × Compétence × 0,01 + fArmorRatingBase + Bonus) × Valeur × fShieldScalingFactor + fShieldBaseFactor
```

- Exemple : Compétence = 0, Bonus = 0, Valeur = 1
- Résultat : **0,65**
- Certitude : noms supposés
- Fonction : [[sub_141578030]]
- Cheat Engine : `Project76Profile.exe+1578030`
- Appelée par : [[sub_142B61F90]]

## Réglages utilisés

- [[fArmorRatingMax]] = 2,5
- [[fArmorRatingBase]] = 1
- [[fShieldScalingFactor]] = 0,2
- [[fShieldBaseFactor]] = 0,45

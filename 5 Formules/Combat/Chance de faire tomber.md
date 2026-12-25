---
type: "formule"
role: "Utilisée si le coup retire plus de fKnockdownCurrentHealthThreshold % de la vie actuelle. Chute sûre au-dessus de fKnockdownBaseHealthThreshold % de la vie maximum."
calcul: "MIN((Dégâts × fKnockdownDamageMult + fKnockdownDamageBase) ÷ (fKnockdownAgilMult × 50 + fKnockdownAgilBase) ; fKnockdownChance)"
categorie: "Combat"
certitude: "lu dans le code"
---
# Chance de faire tomber

Système : [[Combat et armes]] · Catégorie : [[Formules - Combat]]

Utilisée si le coup retire plus de fKnockdownCurrentHealthThreshold % de la vie actuelle. Chute sûre au-dessus de fKnockdownBaseHealthThreshold % de la vie maximum.

```text
MIN((Dégâts × fKnockdownDamageMult + fKnockdownDamageBase) ÷ (fKnockdownAgilMult × 50 + fKnockdownAgilBase) ; fKnockdownChance)
```

- Exemple : Dégâts = 30
- Résultat : **0,18**
- Certitude : lu dans le code
- Fonction : [[sub_1415787F0]]
- Cheat Engine : `Project76Profile.exe+15787F0`
- Appelée par : [[sub_142B54DB0]]

## Réglages utilisés

- [[fKnockdownDamageMult]] = 0,3
- [[fKnockdownDamageBase]] = 0
- [[fKnockdownAgilMult]] = 1
- [[fKnockdownAgilBase]] = 0
- [[fKnockdownChance]] = 0,25

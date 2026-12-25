---
type: "formule"
role: "Part de la vitesse maximum."
calcul: "(Puissance - fArrowMinPower) ÷ (1 - fArrowMinPower) × (1 - fArrowMinVelocity) + fArrowMinVelocity"
categorie: "Armes"
certitude: "noms supposés"
---
# Vitesse d'une flèche

Système : [[Combat et armes]] · Catégorie : [[Formules - Armes]]

Part de la vitesse maximum.

```text
(Puissance - fArrowMinPower) ÷ (1 - fArrowMinPower) × (1 - fArrowMinVelocity) + fArrowMinVelocity
```

- Exemple : Puissance = 0,7
- Résultat : **0,6308**
- Certitude : noms supposés
- Fonction : [[sub_141578AF0]]
- Cheat Engine : `Project76Profile.exe+1578AF0`
- Appelée par : `sub_142B73BE0`

## Réglages utilisés

- [[fArrowMinPower]] = 0,35
- [[fArrowMinVelocity]] = 0,2

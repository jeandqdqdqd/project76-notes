---
type: "formule"
role: "Un tir faible retombe plus vite."
calcul: "fArrowWeakGravity - (fArrowWeakGravity - Gravité projectile) × Puissance"
categorie: "Armes"
certitude: "lu dans le code"
---
# Gravité d'une flèche

Système : [[Combat et armes]] · Catégorie : [[Formules - Armes]]

Un tir faible retombe plus vite.

```text
fArrowWeakGravity - (fArrowWeakGravity - Gravité projectile) × Puissance
```

- Exemple : Gravité projectile = 1, Puissance = 0,5
- Résultat : **1,375**
- Certitude : lu dans le code
- Fonction : [[sub_142B40CC0]]
- Cheat Engine : `Project76Profile.exe+2B40CC0`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fArrowWeakGravity]] = 1,75

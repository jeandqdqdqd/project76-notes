---
type: "formule"
role: "La hauteur compte moins que la distance au sol."
calcul: "(Distance sol ^ 2 + (Hauteur × fDetectionDistanceHeightMult) ^ 2) ^ 0,5"
categorie: "Discrétion"
certitude: "lu dans le code"
---
# Distance avec la hauteur

Système : [[Discrétion]] · Catégorie : [[Formules - Discrétion]]

La hauteur compte moins que la distance au sol.

```text
(Distance sol ^ 2 + (Hauteur × fDetectionDistanceHeightMult) ^ 2) ^ 0,5
```

- Exemple : Distance sol = 1000, Hauteur = 400
- Résultat : **1004,9876**
- Certitude : lu dans le code
- Fonction : [[sub_1429684F0]]
- Cheat Engine : `Project76Profile.exe+29684F0`
- Appelée par : `sub_1428FC850`<br>[[sub_1428FC900]]<br>`sub_1428FC9F0`<br>[[sub_142905820]]

## Réglages utilisés

- [[fDetectionDistanceHeightMult]] = 0,25

---
type: "formule"
role: "1 tout près, 0 à la distance maximum."
calcul: "MAX((Distance max - Distance) ÷ Distance max ; 0) ^ fSneakDistanceAttenuationExponent"
categorie: "Discrétion"
certitude: "lu dans le code"
---
# Effet de la distance

Système : [[Discrétion]] · Catégorie : [[Formules - Discrétion]]

1 tout près, 0 à la distance maximum.

```text
MAX((Distance max - Distance) ÷ Distance max ; 0) ^ fSneakDistanceAttenuationExponent
```

- Exemple : Distance max = 4096, Distance = 1024
- Résultat : **0,5625**
- Certitude : lu dans le code
- Fonction : [[sub_141573B00]]
- Cheat Engine : `Project76Profile.exe+1573B00`
- Appelée par : `sub_1428FC850`<br>[[sub_1428FC900]]<br>`sub_1428FC9F0`<br>[[sub_142905820]]

## Réglages utilisés

- [[fSneakDistanceAttenuationExponent]] = 2

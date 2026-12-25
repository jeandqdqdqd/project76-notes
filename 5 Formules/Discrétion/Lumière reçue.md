---
type: "formule"
role: "En intérieur. En extérieur, le jeu prend fSneakLightExteriorMult."
calcul: "Lumière × fSneakLightMult + fDetectionSneakLightMod"
categorie: "Discrétion"
certitude: "lu dans le code"
---
# Lumière reçue

Système : [[Discrétion]] · Catégorie : [[Formules - Discrétion]]

En intérieur. En extérieur, le jeu prend fSneakLightExteriorMult.

```text
Lumière × fSneakLightMult + fDetectionSneakLightMod
```

- Exemple : Lumière = 100
- Résultat : **48,0**
- Certitude : lu dans le code
- Fonction : [[sub_141573B00]]
- Cheat Engine : `Project76Profile.exe+1573B00`
- Appelée par : `sub_1428FC850`<br>[[sub_1428FC900]]<br>`sub_1428FC9F0`<br>[[sub_142905820]]

## Réglages utilisés

- [[fSneakLightMult]] = 0,33
- [[fDetectionSneakLightMod]] = 15

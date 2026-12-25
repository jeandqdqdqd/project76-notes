---
type: "formule"
role: "Même calcul dehors."
calcul: "Lumière × fSneakLightExteriorMult + fDetectionSneakLightMod"
categorie: "Discrétion"
certitude: "lu dans le code"
---
# Lumière reçue en extérieur

Système : [[Discrétion]] · Catégorie : [[Formules - Discrétion]]

Même calcul dehors.

```text
Lumière × fSneakLightExteriorMult + fDetectionSneakLightMod
```

- Exemple : Lumière = 100
- Résultat : **65,0**
- Certitude : lu dans le code
- Fonction : [[sub_141573B00]]
- Cheat Engine : `Project76Profile.exe+1573B00`
- Appelée par : `sub_1428FC850`<br>[[sub_1428FC900]]<br>`sub_1428FC9F0`<br>[[sub_142905820]]

## Réglages utilisés

- [[fSneakLightExteriorMult]] = 0,5
- [[fDetectionSneakLightMod]] = 15

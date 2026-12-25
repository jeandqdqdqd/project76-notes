---
type: "formule"
role: "Distance où la note de vue atteint le seuil."
calcul: "MIN(Distance max - ((Seuil - fSneakVisualBaseValue + Décalage) ÷ (Note vue - fSneakVisualBaseValue + Décalage)) ^ (1 ÷ fSneakDistanceAttenuationExponent) × (Distance max - Distance) ; Distance max)"
categorie: "Discrétion"
certitude: "noms supposés"
---
# Distance de vue

Système : [[Discrétion]] · Catégorie : [[Formules - Discrétion]]

Distance où la note de vue atteint le seuil.

```text
MIN(Distance max - ((Seuil - fSneakVisualBaseValue + Décalage) ÷ (Note vue - fSneakVisualBaseValue + Décalage)) ^ (1 ÷ fSneakDistanceAttenuationExponent) × (Distance max - Distance) ; Distance max)
```

- Exemple : Distance max = 4096, Distance = 1000, Note vue = 30, Seuil = 0, Décalage = 0
- Résultat : **2137,9177**
- Certitude : noms supposés
- Fonction : [[sub_141574020]]
- Cheat Engine : `Project76Profile.exe+1574020`
- Appelée par : `sub_1428FC850`<br>[[sub_1428FC900]]

## Réglages utilisés

- [[fSneakVisualBaseValue]] = -20
- [[fSneakDistanceAttenuationExponent]] = 2

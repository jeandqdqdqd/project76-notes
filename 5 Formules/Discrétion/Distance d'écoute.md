---
type: "formule"
role: "Même calcul pour le bruit."
calcul: "MIN(Distance max - ((Seuil - fSneakSoundBaseValue) ÷ (Note bruit - fSneakSoundBaseValue)) ^ (1 ÷ fSneakDistanceAttenuationExponent) × (Distance max - Distance) ; Distance max)"
categorie: "Discrétion"
certitude: "noms supposés"
---
# Distance d'écoute

Système : [[Discrétion]] · Catégorie : [[Formules - Discrétion]]

Même calcul pour le bruit.

```text
MIN(Distance max - ((Seuil - fSneakSoundBaseValue) ÷ (Note bruit - fSneakSoundBaseValue)) ^ (1 ÷ fSneakDistanceAttenuationExponent) × (Distance max - Distance) ; Distance max)
```

- Exemple : Distance max = 4096, Distance = 1000, Note bruit = 30, Seuil = 0
- Résultat : **2137,9177**
- Certitude : noms supposés
- Fonction : [[sub_1415740D0]]
- Cheat Engine : `Project76Profile.exe+15740D0`
- Appelée par : `sub_1428FC9F0`

## Réglages utilisés

- [[fSneakSoundBaseValue]] = -20
- [[fSneakDistanceAttenuationExponent]] = 2

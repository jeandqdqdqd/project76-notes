---
type: "formule"
role: "Vitesse_météo va de 0 à 255."
calcul: "Vitesse météo × 0,003921569 × (fWeatherTransMax - fWeatherTransMin) + fWeatherTransMin"
categorie: "Monde et météo"
certitude: "noms supposés"
---
# Fondu entre deux météos

Système : [[Monde et lieux]] · Catégorie : [[Formules - Monde et météo]]

Vitesse\_météo va de 0 à 255.

```text
Vitesse météo × 0,003921569 × (fWeatherTransMax - fWeatherTransMin) + fWeatherTransMin
```

- Exemple : Vitesse météo = 128
- Résultat : **1,5109**
- Certitude : noms supposés
- Fonction : [[sub_14155BF00]]
- Cheat Engine : `Project76Profile.exe+155BF00`
- Appelée par : [[sub_14155BB00]]

## Réglages utilisés

- [[fWeatherTransMax]] = 3
- [[fWeatherTransMin]] = 0,01

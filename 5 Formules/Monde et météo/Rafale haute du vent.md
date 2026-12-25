---
type: "formule"
calcul: "(1 - Turbulence + Turbulence × fWindSpeedHighestHighMultiplier) × Vitesse vent"
categorie: "Monde et météo"
certitude: "lu dans le code"
---
# Rafale haute du vent

Système : [[Monde et lieux]] · Catégorie : [[Formules - Monde et météo]]



```text
(1 - Turbulence + Turbulence × fWindSpeedHighestHighMultiplier) × Vitesse vent
```

- Exemple : Turbulence = 0,3, Vitesse vent = 1
- Résultat : **1,15**
- Certitude : lu dans le code
- Fonction : [[sub_14155DA10]]
- Cheat Engine : `Project76Profile.exe+155DA10`
- Appelée par : `sub_14259B520`

## Réglages utilisés

- [[fWindSpeedHighestHighMultiplier]] = 1,5

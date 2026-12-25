---
type: "formule"
role: "Turbulence entre 0 et 1."
calcul: "(1 - Turbulence) × fWindLowestFrequency + Turbulence × fWindHighestFrequency"
categorie: "Monde et météo"
certitude: "lu dans le code"
---
# Fréquence du vent

Système : [[Monde et lieux]] · Catégorie : [[Formules - Monde et météo]]

Turbulence entre 0 et 1.

```text
(1 - Turbulence) × fWindLowestFrequency + Turbulence × fWindHighestFrequency
```

- Exemple : Turbulence = 0,3
- Résultat : **1,55**
- Certitude : lu dans le code
- Fonction : [[sub_14155DA10]]
- Cheat Engine : `Project76Profile.exe+155DA10`
- Appelée par : `sub_14259B520`

## Réglages utilisés

- [[fWindLowestFrequency]] = 0,5
- [[fWindHighestFrequency]] = 4

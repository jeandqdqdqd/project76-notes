---
type: "formule"
role: "Hasard entre 0 et 1. Les gros niveaux sont rares."
calcul: "Hasard ^ fEpicLootWeighting × (Niveau max - Niveau min) + Niveau min"
categorie: "Butin et objets"
certitude: "noms supposés"
---
# Niveau tiré d'un butin épique

Système : [[Inventaire et objets]] · Catégorie : [[Formules - Butin et objets]]

Hasard entre 0 et 1. Les gros niveaux sont rares.

```text
Hasard ^ fEpicLootWeighting × (Niveau max - Niveau min) + Niveau min
```

- Exemple : Hasard = 0,5, Niveau max = 80, Niveau min = 40
- Résultat : **42,5**
- Certitude : noms supposés
- Fonction : [[sub_140D23A40]]
- Cheat Engine : `Project76Profile.exe+D23A40`
- Appelée par : `sub_140D1EC20`<br>[[sub_140D20F40]]

## Réglages utilisés

- [[fEpicLootWeighting]] = 4

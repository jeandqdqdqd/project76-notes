---
type: "formule"
role: "Haut de la fourchette."
calcul: "fEpicLootMaxPCLevelMult × Niveau joueur + fEpicLootMaxPCLevelBase + fEpicLootMaxZoneLevelBase + fEpicLootMaxZoneLevelMult × Niveau zone"
categorie: "Butin et objets"
certitude: "noms supposés"
---
# Niveau maximum d'un butin épique

Système : [[Inventaire et objets]] · Catégorie : [[Formules - Butin et objets]]

Haut de la fourchette.

```text
fEpicLootMaxPCLevelMult × Niveau joueur + fEpicLootMaxPCLevelBase + fEpicLootMaxZoneLevelBase + fEpicLootMaxZoneLevelMult × Niveau zone
```

- Exemple : Niveau joueur = 50, Niveau zone = 30
- Résultat : **80,0**
- Certitude : noms supposés
- Fonction : [[sub_140D23A40]]
- Cheat Engine : `Project76Profile.exe+D23A40`
- Appelée par : `sub_140D1EC20`<br>[[sub_140D20F40]]

## Réglages utilisés

- [[fEpicLootMaxPCLevelMult]] = 1
- [[fEpicLootMaxPCLevelBase]] = 0
- [[fEpicLootMaxZoneLevelBase]] = 0
- [[fEpicLootMaxZoneLevelMult]] = 1

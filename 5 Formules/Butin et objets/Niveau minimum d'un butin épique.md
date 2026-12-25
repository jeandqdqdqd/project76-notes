---
type: "formule"
role: "Bas de la fourchette."
calcul: "fEpicLootMinPCLevelMult × Niveau joueur + fEpicLootMinPCLevelBase + fEpicLootMinZoneLevelBase + fEpicLootMinZoneLevelMult × Niveau zone"
categorie: "Butin et objets"
certitude: "noms supposés"
---
# Niveau minimum d'un butin épique

Système : [[Inventaire et objets]] · Catégorie : [[Formules - Butin et objets]]

Bas de la fourchette.

```text
fEpicLootMinPCLevelMult × Niveau joueur + fEpicLootMinPCLevelBase + fEpicLootMinZoneLevelBase + fEpicLootMinZoneLevelMult × Niveau zone
```

- Exemple : Niveau joueur = 50, Niveau zone = 30
- Résultat : **40,0**
- Certitude : noms supposés
- Fonction : [[sub_140D23A40]]
- Cheat Engine : `Project76Profile.exe+D23A40`
- Appelée par : `sub_140D1EC20`<br>[[sub_140D20F40]]

## Réglages utilisés

- [[fEpicLootMinPCLevelMult]] = 0,5
- [[fEpicLootMinPCLevelBase]] = 0
- [[fEpicLootMinZoneLevelBase]] = 0
- [[fEpicLootMinZoneLevelMult]] = 0,5

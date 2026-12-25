---
type: "formule"
role: "Valable à partir du niveau 6. Les 5 premiers niveaux ont des valeurs fixes."
calcul: "(Niveau - 5) × (Niveau - 6) × 0,5 × fBabylonXPBase × fBabylonXPGrowth + (Niveau - 5) × fBabylonXPBase + 2400"
categorie: "Joueur"
certitude: "lu dans le code"
---
# Expérience totale, Nuclear Winter

Système : [[Joueur]] · Catégorie : [[Formules - Joueur]]

Valable à partir du niveau 6. Les 5 premiers niveaux ont des valeurs fixes.

```text
(Niveau - 5) × (Niveau - 6) × 0,5 × fBabylonXPBase × fBabylonXPGrowth + (Niveau - 5) × fBabylonXPBase + 2400
```

- Exemple : Niveau = 20
- Résultat : **21600,0**
- Certitude : lu dans le code
- Fonction : [[sub_141586750]]
- Cheat Engine : `Project76Profile.exe+1586750`
- Appelée par : `sub_1421AE5E0`

## Réglages utilisés

- [[fBabylonXPBase]] = 1000
- [[fBabylonXPGrowth]] = 0,04

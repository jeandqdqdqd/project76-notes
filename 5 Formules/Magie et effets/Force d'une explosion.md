---
type: "formule"
role: "Force qui projette les corps, plus faible au bord."
calcul: "fMagicExplosionPowerMult × (1 - (Distance ÷ Rayon) ^ 2) × Puissance + fMagicExplosionPowerBase - Agilité × fMagicExplosionAgilityMult"
categorie: "Magie et effets"
certitude: "noms supposés"
---
# Force d'une explosion

Système : [[Perks, magie et effets]] · Catégorie : [[Formules - Magie et effets]]

Force qui projette les corps, plus faible au bord.

```text
fMagicExplosionPowerMult × (1 - (Distance ÷ Rayon) ^ 2) × Puissance + fMagicExplosionPowerBase - Agilité × fMagicExplosionAgilityMult
```

- Exemple : Distance = 100, Rayon = 200, Puissance = 50, Agilité = 5
- Résultat : **115,0**
- Certitude : noms supposés
- Fonction : [[sub_1415882A0]]
- Cheat Engine : `Project76Profile.exe+15882A0`
- Appelée par : [[sub_1424E15B0]]<br>[[sub_1424E2500]]

## Réglages utilisés

- [[fMagicExplosionPowerMult]] = 0,4
- [[fMagicExplosionPowerBase]] = 100
- [[fMagicExplosionAgilityMult]] = 0

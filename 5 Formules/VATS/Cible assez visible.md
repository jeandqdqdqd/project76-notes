---
type: "formule"
role: "Il faut plus de pixels visibles que ce résultat pour que la cible compte comme visible."
calcul: "Pixels total × fVATSMinimumVisibility"
categorie: "VATS"
certitude: "noms supposés"
---
# Cible assez visible

Système : [[VATS]] · Catégorie : [[Formules - VATS]]

Il faut plus de pixels visibles que ce résultat pour que la cible compte comme visible.

```text
Pixels total × fVATSMinimumVisibility
```

- Exemple : Pixels total = 1000
- Résultat : **100,0**
- Certitude : noms supposés
- Fonction : [[sub_1424237D0]]
- Cheat Engine : `Project76Profile.exe+24237D0`
- Appelée par : `sub_142415160`<br>[[sub_142419F60]]

## Réglages utilisés

- [[fVATSMinimumVisibility]] = 0,1

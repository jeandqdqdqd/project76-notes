---
type: "formule"
role: "Réduction = 1 − ((A × dégâts + B) ÷ (C × armure + D)) puissance E, bornée. A à E viennent des données du jeu, donc ils ne sont pas dans l'exe."
calcul: "Dégâts × (1 - Réduction)"
categorie: "Armure et dégâts"
certitude: "noms supposés"
---
# Dégâts après armure

Système : [[Combat et armes]] · Catégorie : [[Formules - Armure et dégâts]]

Réduction = 1 − ((A × dégâts + B) ÷ (C × armure + D)) puissance E, bornée. A à E viennent des données du jeu, donc ils ne sont pas dans l'exe.

```text
Dégâts × (1 - Réduction)
```

- Exemple : Dégâts = 100, Réduction = 0,5
- Résultat : **50,0**
- Certitude : noms supposés
- Fonction : [[sub_141577B30]]
- Cheat Engine : `Project76Profile.exe+1577B30`
- Appelée par : `sub_141577D00`

## Réglages utilisés

- 

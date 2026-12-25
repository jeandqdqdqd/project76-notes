---
type: "formule"
role: "Transforme la position du stick en vitesse de regard."
calcul: "fLookGraphCoefficient2 × Stick ^ 2 + fLookGraphCoefficient1 × Stick + (fLookGraphCoefficient4 × Stick ^ 2 + fLookGraphCoefficient3 × Stick) × Stick ^ 2"
categorie: "Commandes et caméra"
certitude: "noms supposés"
---
# Courbe du stick

Système : [[Joueur]] · Catégorie : [[Formules - Commandes et caméra]]

Transforme la position du stick en vitesse de regard.

```text
fLookGraphCoefficient2 × Stick ^ 2 + fLookGraphCoefficient1 × Stick + (fLookGraphCoefficient4 × Stick ^ 2 + fLookGraphCoefficient3 × Stick) × Stick ^ 2
```

- Exemple : Stick = 0,5
- Résultat : **0,1683**
- Certitude : noms supposés
- Fonction : [[sub_142AD8CD0]]
- Cheat Engine : `Project76Profile.exe+2AD8CD0`
- Appelée par : [[sub_141B85B50]]<br>[[sub_141B85BF0]]<br>[[sub_142ADBB40]]<br>[[sub_142EB6A00]]

## Réglages utilisés

- [[fLookGraphCoefficient2]] = -0,382666
- [[fLookGraphCoefficient1]] = 0,115141
- [[fLookGraphCoefficient4]] = -0,754499
- [[fLookGraphCoefficient3]] = 2,02865

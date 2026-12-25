---
type: "formule"
role: "Le jeu garde une part."
calcul: "(1 - fBountyRewardServerCut) × Prime"
categorie: "Commerce et argent"
certitude: "lu dans le code"
---
# Prime touchée

Système : [[Commerce et boutique]] · Catégorie : [[Formules - Commerce et argent]]

Le jeu garde une part.

```text
(1 - fBountyRewardServerCut) × Prime
```

- Exemple : Prime = 100
- Résultat : **50,0**
- Certitude : lu dans le code
- Fonction : [[sub_14188F1D0]]
- Cheat Engine : `Project76Profile.exe+188F1D0`
- Appelée par : [[sub_141FDCBF0]]<br>[[sub_142002E80]]<br>[[sub_1422A30B0]]<br>[[sub_1422AB020]]

## Réglages utilisés

- [[fBountyRewardServerCut]] = 0,5

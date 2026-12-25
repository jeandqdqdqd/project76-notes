---
type: "formule"
role: "Ce que tu paies à un marchand. Si le jeu a chargé une courbe, elle remplace ce calcul."
calcul: "Prix × MAX(fBarterMax - (fBarterMax - fBarterMin) × Charisme × 0,1 ; fBarterBuyMax)"
categorie: "Commerce et argent"
certitude: "une courbe peut remplacer"
---
# Prix d'achat

Système : [[Commerce et boutique]] · Catégorie : [[Formules - Commerce et argent]]

Ce que tu paies à un marchand. Si le jeu a chargé une courbe, elle remplace ce calcul.

```text
Prix × MAX(fBarterMax - (fBarterMax - fBarterMin) × Charisme × 0,1 ; fBarterBuyMax)
```

- Exemple : Prix = 100, Charisme = 5
- Résultat : **275,0**
- Certitude : une courbe peut remplacer
- Fonction : [[sub_1415747A0]]
- Cheat Engine : `Project76Profile.exe+15747A0`
- Appelée par : [[sub_141585F40]]

## Réglages utilisés

- [[fBarterMax]] = 3,5
- [[fBarterMin]] = 2
- [[fBarterBuyMax]] = 0,75

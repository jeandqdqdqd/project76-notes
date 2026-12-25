---
type: "formule"
role: "Ce que le marchand te donne. Si le jeu a chargé une courbe, elle remplace ce calcul."
calcul: "Prix × MIN(1 ÷ (fBarterMax - (fBarterMax - fBarterMin) × Charisme × 0,1) ; fBarterSellMax)"
categorie: "Commerce et argent"
certitude: "une courbe peut remplacer"
---
# Prix de vente

Système : [[Commerce et boutique]] · Catégorie : [[Formules - Commerce et argent]]

Ce que le marchand te donne. Si le jeu a chargé une courbe, elle remplace ce calcul.

```text
Prix × MIN(1 ÷ (fBarterMax - (fBarterMax - fBarterMin) × Charisme × 0,1) ; fBarterSellMax)
```

- Exemple : Prix = 100, Charisme = 5
- Résultat : **36,3636**
- Certitude : une courbe peut remplacer
- Fonction : [[sub_1415747A0]]
- Cheat Engine : `Project76Profile.exe+15747A0`
- Appelée par : [[sub_141585F40]]

## Réglages utilisés

- [[fBarterMax]] = 3,5
- [[fBarterMin]] = 2
- [[fBarterSellMax]] = 0,5

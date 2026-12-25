---
type: "formule"
role: "En capsules, arrondi, au moins 1. Des perks peuvent le changer. Si le jeu a chargé une courbe, elle remplace ce calcul."
calcul: "Distance ÷ fTravelDistancePerCurrency × Mult niveau"
categorie: "Commerce et argent"
certitude: "une courbe peut remplacer"
---
# Voyage rapide

Système : [[Commerce et boutique]] · Catégorie : [[Formules - Commerce et argent]]

En capsules, arrondi, au moins 1. Des perks peuvent le changer. Si le jeu a chargé une courbe, elle remplace ce calcul.

```text
Distance ÷ fTravelDistancePerCurrency × Mult niveau
```

- Exemple : Distance = 150000, Mult niveau = 1
- Résultat : **15,0**
- Certitude : une courbe peut remplacer
- Fonction : [[sub_141587270]]
- Cheat Engine : `Project76Profile.exe+1587270`
- Appelée par : `sub_141889D10`<br>[[sub_141EEDBC0]]<br>`sub_141FCFCB0`<br>`sub_141FD5B00`<br>… (6 en tout)

## Réglages utilisés

- [[fTravelDistancePerCurrency]] = 10000

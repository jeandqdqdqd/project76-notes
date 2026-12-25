---
type: "formule"
role: "Si tu redéplaces avant fMoveCampCostPenaltyDurationInSeconds secondes. Sinon, c'est fMoveCampCost seul. Si le jeu a chargé une courbe, elle remplace ce calcul."
calcul: "fMoveCampCost × fMoveCampCostPenaltyMultiplier"
categorie: "Commerce et argent"
certitude: "une courbe peut remplacer"
---
# Déplacer le CAMP

Système : [[Commerce et boutique]] · Catégorie : [[Formules - Commerce et argent]]

Si tu redéplaces avant fMoveCampCostPenaltyDurationInSeconds secondes. Sinon, c'est fMoveCampCost seul. Si le jeu a chargé une courbe, elle remplace ce calcul.

```text
fMoveCampCost × fMoveCampCostPenaltyMultiplier
```

- Exemple : Rien à choisir
- Résultat : **10,0**
- Certitude : une courbe peut remplacer
- Fonction : [[sub_141587050]]
- Cheat Engine : `Project76Profile.exe+1587050`
- Appelée par : `sub_1418926E0`<br>[[sub_1424A2D90]]<br>`sub_1424A6710`

## Réglages utilisés

- [[fMoveCampCost]] = 10
- [[fMoveCampCostPenaltyMultiplier]] = 1

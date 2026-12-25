---
type: "formule"
role: "Durée de 1 ou plus. Multiplié par fMagicRangeTargetCostMult pour un effet à distance."
calcul: "(Durée × fMagicDurMagBaseCostMult × MAX(Puissance ; 1)) ^ fMagicCostScale × MAX(Zone × fMagicAreaBaseCostMult ; 1) × Coût base"
categorie: "Magie et effets"
certitude: "lu dans le code"
---
# Coût d'un effet

Système : [[Perks, magie et effets]] · Catégorie : [[Formules - Magie et effets]]

Durée de 1 ou plus. Multiplié par fMagicRangeTargetCostMult pour un effet à distance.

```text
(Durée × fMagicDurMagBaseCostMult × MAX(Puissance ; 1)) ^ fMagicCostScale × MAX(Zone × fMagicAreaBaseCostMult ; 1) × Coût base
```

- Exemple : Durée = 10, Puissance = 20, Zone = 0, Coût base = 1
- Résultat : **26,9857**
- Certitude : lu dans le code
- Fonction : [[sub_141588130]]
- Cheat Engine : `Project76Profile.exe+1588130`
- Appelée par : `sub_140B8FD80`<br>`sub_140B8FEC0`<br>[[sub_1424E15B0]]

## Réglages utilisés

- [[fMagicDurMagBaseCostMult]] = 0,1
- [[fMagicCostScale]] = 1,1
- [[fMagicAreaBaseCostMult]] = 0

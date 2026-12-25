---
type: "formule"
role: "Le cœur du VATS pour une arme à distance : arme × visibilité × membre × distance. Des perks modifient ensuite le résultat. « Terme distance » vient des deux lignes suivantes."
calcul: "(fVATSChancePerceptionMultiplier × Perception + fVATSChanceWeaponBaseMultiplier × Précision arme + fVATSChanceWeaponPerceptionOffset) × ((MAX(1 - Bras cassés × 0,5 ; 0) × fVATSChanceArmConditionMult + fVATSChanceArmConditionBase) × MIN(MAX(Part visible ÷ fVATSChancePartVisibilityMax ; 0) ; 1)) × (fVATSChanceBodyPartMultiplier × Valeur membre + fVATSChanceBodyPartOffset) × (fVATSChanceDistanceMultiplier × Terme distance + fVATSChanceDistanceOffset) + fVATSChanceOffset"
categorie: "VATS"
certitude: "noms supposés"
---
# Chance de toucher

Système : [[VATS]] · Catégorie : [[Formules - VATS]]

Le cœur du VATS pour une arme à distance : arme × visibilité × membre × distance. Des perks modifient ensuite le résultat. « Terme distance » vient des deux lignes suivantes.

```text
(fVATSChancePerceptionMultiplier × Perception + fVATSChanceWeaponBaseMultiplier × Précision arme + fVATSChanceWeaponPerceptionOffset) × ((MAX(1 - Bras cassés × 0,5 ; 0) × fVATSChanceArmConditionMult + fVATSChanceArmConditionBase) × MIN(MAX(Part visible ÷ fVATSChancePartVisibilityMax ; 0) ; 1)) × (fVATSChanceBodyPartMultiplier × Valeur membre + fVATSChanceBodyPartOffset) × (fVATSChanceDistanceMultiplier × Terme distance + fVATSChanceDistanceOffset) + fVATSChanceOffset
```

- Exemple : Perception = 10, Précision arme = 0,7, Bras cassés = 0, Part visible = 0,8, Valeur membre = 50, Terme distance = 0,5
- Résultat : **0,6452**
- Certitude : noms supposés
- Fonction : [[sub_141579320]]
- Cheat Engine : `Project76Profile.exe+1579320`
- Appelée par : [[sub_142417430]]

## Réglages utilisés

- [[fVATSChancePerceptionMultiplier]] = 0,004
- [[fVATSChanceWeaponBaseMultiplier]] = 0,03
- [[fVATSChanceWeaponPerceptionOffset]] = 0,05
- [[fVATSChanceArmConditionMult]] = 0,8
- [[fVATSChanceArmConditionBase]] = 0,2
- [[fVATSChancePartVisibilityMax]] = 0,8
- [[fVATSChanceBodyPartMultiplier]] = 0,075
- [[fVATSChanceBodyPartOffset]] = 0
- [[fVATSChanceDistanceMultiplier]] = 3
- [[fVATSChanceDistanceOffset]] = 0,05
- [[fVATSChanceOffset]] = 0

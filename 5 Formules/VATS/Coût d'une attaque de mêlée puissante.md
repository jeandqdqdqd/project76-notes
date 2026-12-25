---
type: "formule"
role: "Coût en PA dans le VATS."
calcul: "Coût arme × fActionPointsPowerAttackMult × fActionPointsVATSMeleeMult"
categorie: "VATS"
certitude: "lu dans le code"
---
# Coût d'une attaque de mêlée puissante

Système : [[VATS]] · Catégorie : [[Formules - VATS]]

Coût en PA dans le VATS.

```text
Coût arme × fActionPointsPowerAttackMult × fActionPointsVATSMeleeMult
```

- Exemple : Coût arme = 30
- Résultat : **45,0**
- Certitude : lu dans le code
- Fonction : [[sub_1415C0200]]
- Cheat Engine : `Project76Profile.exe+15C0200`
- Appelée par : [[sub_1415BFFF0]]

## Réglages utilisés

- [[fActionPointsPowerAttackMult]] = 1,5
- [[fActionPointsVATSMeleeMult]] = 1

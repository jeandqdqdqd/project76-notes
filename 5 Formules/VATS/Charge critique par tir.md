---
type: "formule"
role: "Remplissage de la barre de critique. Si le jeu a chargé une courbe, elle remplace ce calcul."
calcul: "fVATSCriticalChargeBase + Chance × fVATSCriticalChargeMult + Bonus × fVATSCriticalChargeBonusMult"
categorie: "VATS"
certitude: "une courbe peut remplacer"
---
# Charge critique par tir

Système : [[VATS]] · Catégorie : [[Formules - VATS]]

Remplissage de la barre de critique. Si le jeu a chargé une courbe, elle remplace ce calcul.

```text
fVATSCriticalChargeBase + Chance × fVATSCriticalChargeMult + Bonus × fVATSCriticalChargeBonusMult
```

- Exemple : Chance = 10, Bonus = 0
- Résultat : **20,0**
- Certitude : une courbe peut remplacer
- Fonction : [[sub_141586D80]]
- Cheat Engine : `Project76Profile.exe+1586D80`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fVATSCriticalChargeBase]] = 5
- [[fVATSCriticalChargeMult]] = 1,5
- [[fVATSCriticalChargeBonusMult]] = 1

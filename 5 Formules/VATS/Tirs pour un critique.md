---
type: "formule"
role: "Déduit : limite divisée par la charge d'un tir. Arrondis au nombre supérieur. fVATSCriticalChargeLimit est lu dans une autre fonction (sub_14241BC80)."
calcul: "fVATSCriticalChargeLimit ÷ (fVATSCriticalChargeBase + Chance × fVATSCriticalChargeMult)"
categorie: "VATS"
certitude: "noms supposés"
---
# Tirs pour un critique

Système : [[VATS]] · Catégorie : [[Formules - VATS]]

Déduit : limite divisée par la charge d'un tir. Arrondis au nombre supérieur. fVATSCriticalChargeLimit est lu dans une autre fonction (sub\_14241BC80).

```text
fVATSCriticalChargeLimit ÷ (fVATSCriticalChargeBase + Chance × fVATSCriticalChargeMult)
```

- Exemple : Chance = 10
- Résultat : **5,0**
- Certitude : noms supposés
- Fonction : [[sub_141586D80]]
- Cheat Engine : `Project76Profile.exe+1586D80`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fVATSCriticalChargeLimit]] = 100
- [[fVATSCriticalChargeBase]] = 5
- [[fVATSCriticalChargeMult]] = 1,5

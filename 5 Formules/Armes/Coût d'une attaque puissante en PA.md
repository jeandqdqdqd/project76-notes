---
type: "formule"
role: "PA dépensés hors VATS."
calcul: "(fActionPointsAttackWeaponMult × Poids arme + fActionPointsAttackWeaponBase) × fPowerAttackActionPointsPenalty"
categorie: "Armes"
certitude: "noms supposés"
---
# Coût d'une attaque puissante en PA

Système : [[Combat et armes]] · Catégorie : [[Formules - Armes]]

PA dépensés hors VATS.

```text
(fActionPointsAttackWeaponMult × Poids arme + fActionPointsAttackWeaponBase) × fPowerAttackActionPointsPenalty
```

- Exemple : Poids arme = 10
- Résultat : **40,0**
- Certitude : noms supposés
- Fonction : [[sub_1415785B0]]
- Cheat Engine : `Project76Profile.exe+15785B0`
- Appelée par : [[sub_14163E510]]<br>`sub_14297AB60`<br>`sub_1429AEA70`<br>[[sub_142D583A0]]

## Réglages utilisés

- [[fActionPointsAttackWeaponMult]] = 0,1
- [[fActionPointsAttackWeaponBase]] = 7
- [[fPowerAttackActionPointsPenalty]] = 5

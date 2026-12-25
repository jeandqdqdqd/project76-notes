---
type: "formule"
role: "Note de précision : dispersion, recul et zoom, chacun avec son importance."
calcul: "fWeaponAccuracyRecoilWeight × (1 - MIN(MAX((Recul ÷ Division recul - fWeaponAccuracyRecoilNormalizationMin) ÷ (fWeaponAccuracyRecoilNormalizationMax - fWeaponAccuracyRecoilNormalizationMin) ; 0) ; 1)) + fWeaponAccuracyConeOfFireWeight × (1 - MIN(MAX((Cône - fWeaponAccuracyConeOfFireNormalizationMin) ÷ (fWeaponAccuracyConeOfFireNormalizationMax - fWeaponAccuracyConeOfFireNormalizationMin) ; 0) ; 1)) + fWeaponAccuracyFOVWeight × MIN(MAX((Zoom - fWeaponAccuracyFOVNormalizationMin) ÷ (fWeaponAccuracyFOVNormalizationMax - fWeaponAccuracyFOVNormalizationMin) ; 0) ; 1) + Bonus arme × 0,01"
categorie: "Armes"
certitude: "noms supposés"
---
# Précision affichée

Système : [[Combat et armes]] · Catégorie : [[Formules - Armes]]

Note de précision : dispersion, recul et zoom, chacun avec son importance.

```text
fWeaponAccuracyRecoilWeight × (1 - MIN(MAX((Recul ÷ Division recul - fWeaponAccuracyRecoilNormalizationMin) ÷ (fWeaponAccuracyRecoilNormalizationMax - fWeaponAccuracyRecoilNormalizationMin) ; 0) ; 1)) + fWeaponAccuracyConeOfFireWeight × (1 - MIN(MAX((Cône - fWeaponAccuracyConeOfFireNormalizationMin) ÷ (fWeaponAccuracyConeOfFireNormalizationMax - fWeaponAccuracyConeOfFireNormalizationMin) ; 0) ; 1)) + fWeaponAccuracyFOVWeight × MIN(MAX((Zoom - fWeaponAccuracyFOVNormalizationMin) ÷ (fWeaponAccuracyFOVNormalizationMax - fWeaponAccuracyFOVNormalizationMin) ; 0) ; 1) + Bonus arme × 0,01
```

- Exemple : Recul = 6, Division recul = 1, Cône = 5, Zoom = 3, Bonus arme = 0
- Résultat : **0,71**
- Certitude : noms supposés
- Fonction : [[sub_141577200]]
- Cheat Engine : `Project76Profile.exe+1577200`
- Appelée par : [[sub_141579320]]<br>`sub_14157AB90`

## Réglages utilisés

- [[fWeaponAccuracyRecoilWeight]] = 0,2
- [[fWeaponAccuracyRecoilNormalizationMin]] = 0
- [[fWeaponAccuracyRecoilNormalizationMax]] = 30
- [[fWeaponAccuracyConeOfFireWeight]] = 0,6
- [[fWeaponAccuracyConeOfFireNormalizationMin]] = 0
- [[fWeaponAccuracyConeOfFireNormalizationMax]] = 20
- [[fWeaponAccuracyFOVWeight]] = 0,4
- [[fWeaponAccuracyFOVNormalizationMin]] = 0
- [[fWeaponAccuracyFOVNormalizationMax]] = 12

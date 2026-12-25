---
type: "formule"
role: "La résistance réduit les dégâts au membre. Sans résistance, les dégâts passent en entier."
calcul: "Dégâts × MIN(MAX(((fLimbDamageFactor × Dégâts + fLimbDamageBase) ÷ (Résistance × fLimbArmorFactor + fLimbArmorBase)) ^ fLimbArmorDmgReductionExp ; 1 - fLimbMaxDamageReduction) ; 1 - fLimbMinDamageReduction)"
categorie: "Armure et dégâts"
certitude: "lu dans le code"
---
# Dégâts à un membre

Système : [[Combat et armes]] · Catégorie : [[Formules - Armure et dégâts]]

La résistance réduit les dégâts au membre. Sans résistance, les dégâts passent en entier.

```text
Dégâts × MIN(MAX(((fLimbDamageFactor × Dégâts + fLimbDamageBase) ÷ (Résistance × fLimbArmorFactor + fLimbArmorBase)) ^ fLimbArmorDmgReductionExp ; 1 - fLimbMaxDamageReduction) ; 1 - fLimbMinDamageReduction)
```

- Exemple : Dégâts = 50, Résistance = 100
- Résultat : **19,4253**
- Certitude : lu dans le code
- Fonction : [[sub_14157C5D0]]
- Cheat Engine : `Project76Profile.exe+157C5D0`
- Appelée par : [[sub_1415791A0]]

## Réglages utilisés

- [[fLimbDamageFactor]] = 0,15
- [[fLimbDamageBase]] = 0
- [[fLimbArmorFactor]] = 1
- [[fLimbArmorBase]] = 0
- [[fLimbArmorDmgReductionExp]] = 0,365
- [[fLimbMaxDamageReduction]] = 0,99
- [[fLimbMinDamageReduction]] = 0,01

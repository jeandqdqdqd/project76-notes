---
type: "formule"
role: "Multiplié par fBlockPowerAttackMult contre une attaque puissante."
calcul: "((fArmorRatingMax - fArmorRatingBase) × Compétence × 0,01 + fArmorRatingBase) × Valeur × fBlockWeaponScaling + fBlockWeaponBase"
categorie: "Armure et dégâts"
certitude: "noms supposés"
---
# Blocage avec une arme

Système : [[Combat et armes]] · Catégorie : [[Formules - Armure et dégâts]]

Multiplié par fBlockPowerAttackMult contre une attaque puissante.

```text
((fArmorRatingMax - fArmorRatingBase) × Compétence × 0,01 + fArmorRatingBase) × Valeur × fBlockWeaponScaling + fBlockWeaponBase
```

- Exemple : Compétence = 0, Valeur = 1
- Résultat : **1,2**
- Certitude : noms supposés
- Fonction : [[sub_141578030]]
- Cheat Engine : `Project76Profile.exe+1578030`
- Appelée par : [[sub_142B61F90]]

## Réglages utilisés

- [[fArmorRatingMax]] = 2,5
- [[fArmorRatingBase]] = 1
- [[fBlockWeaponScaling]] = 0,2
- [[fBlockWeaponBase]] = 1

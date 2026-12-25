---
type: "formule"
role: "Dégâts de vie modifiés quand le joueur est à terre."
calcul: "Dégâts × fCombatPlayerBleedoutHealthDamageMult"
categorie: "Combat"
certitude: "noms supposés"
---
# Dégâts du joueur à terre

Système : [[Combat et armes]] · Catégorie : [[Formules - Combat]]

Dégâts de vie modifiés quand le joueur est à terre.

```text
Dégâts × fCombatPlayerBleedoutHealthDamageMult
```

- Exemple : Dégâts = 50
- Résultat : **50,0**
- Certitude : noms supposés
- Fonction : [[sub_142B61F90]]
- Cheat Engine : `Project76Profile.exe+2B61F90`
- Appelée par : `sub_142B5F780`<br>`sub_142B60240`<br>`sub_142B60B60`<br>`sub_142B610E0`

## Réglages utilisés

- [[fCombatPlayerBleedoutHealthDamageMult]] = 1

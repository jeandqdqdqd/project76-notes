---
type: "formule"
role: "Réduction = 1 − ((A × dégâts + B) ÷ (C × armure + D)) puissance E, bornée. A à E sont des réglages, choisis selon le type de dégâts."
calcul: "Dégâts × (1 - Réduction)"
categorie: "Armure et dégâts"
certitude: "noms supposés"
---
# Dégâts après armure

Système : [[Combat et armes]] · Catégorie : [[Formules - Armure et dégâts]]

Réduction = 1 − ((A × dégâts + B) ÷ (C × armure + D)) puissance E, bornée. A à E sont des réglages, choisis selon le type de dégâts.

```text
Dégâts × (1 - Réduction)
```

- Exemple : Dégâts = 100, Réduction = 0,5
- Résultat : **50,0**
- Certitude : noms supposés
- Fonction : [[sub_141577B30]]
- Cheat Engine : `Project76Profile.exe+1577B30`
- Appelée par : `sub_141577D00`

## Réglages utilisés

Pour les dégâts physiques :

- A : `fPhysicalDamageFactor` = 0,15
- B : `fPhysicalDamageBase` = 0
- C : `fPhysicalArmorFactor` = 1
- D : `fPhysicalArmorBase` = 0
- E : `fPhysicalArmorDmgReductionExp` = 0,365
- Limites : `fPhysicalMinDamageReduction` = 0,01 et `fPhysicalMaxDamageReduction` = 0,99

Les autres types ont les mêmes réglages, avec `Fire`, `Frost`, `Energy`, `Shock`, `Rads` ou `Poison` à la place de `Physical`. Le choix se fait dans `sub_14157C7A0`.

Tout le trajet d'un coup : [[Comment marchent les dégâts]].

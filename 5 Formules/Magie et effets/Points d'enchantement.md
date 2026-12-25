---
type: "formule"
role: "Donne 0 si la valeur est 0."
calcul: "Valeur + fEnchantmentPointsMult × Points + fEnchantmentEffectPointsMult × Points effet"
categorie: "Magie et effets"
certitude: "noms supposés"
---
# Points d'enchantement

Système : [[Perks, magie et effets]] · Catégorie : [[Formules - Magie et effets]]

Donne 0 si la valeur est 0.

```text
Valeur + fEnchantmentPointsMult × Points + fEnchantmentEffectPointsMult × Points effet
```

- Exemple : Valeur = 10, Points = 5, Points effet = 5
- Résultat : **50,6**
- Certitude : noms supposés
- Fonction : [[sub_141585450]]
- Cheat Engine : `Project76Profile.exe+1585450`
- Appelée par : `sub_140D952B0`

## Réglages utilisés

- [[fEnchantmentPointsMult]] = 0,12
- [[fEnchantmentEffectPointsMult]] = 8

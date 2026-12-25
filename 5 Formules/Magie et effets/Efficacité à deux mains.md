---
type: "formule"
calcul: "fMagicDualCastingEffectivenessMult × Valeur + fMagicDualCastingEffectivenessBase"
categorie: "Magie et effets"
certitude: "lu dans le code"
---
# Efficacité à deux mains

Système : [[Perks, magie et effets]] · Catégorie : [[Formules - Magie et effets]]



```text
fMagicDualCastingEffectivenessMult × Valeur + fMagicDualCastingEffectivenessBase
```

- Exemple : Valeur = 1
- Résultat : **2,2**
- Certitude : lu dans le code
- Fonction : [[sub_141588620]]
- Cheat Engine : `Project76Profile.exe+1588620`
- Appelée par : `sub_1424C3C00`<br>`sub_1424C5390`<br>`sub_1424D20F0`<br>`sub_1424E45D0`<br>… (5 en tout)

## Réglages utilisés

- [[fMagicDualCastingEffectivenessMult]] = 0
- [[fMagicDualCastingEffectivenessBase]] = 2,2

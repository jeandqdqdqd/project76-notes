---
type: "formule"
role: "Force qui repousse la cible."
calcul: "(Dégâts × fKnockbackDamageMult + fKnockbackDamageBase) × (fKnockbackAgilMult × 50 + fKnockbackAgilBase)"
categorie: "Combat"
certitude: "lu dans le code"
---
# Force de recul d'un coup

Système : [[Combat et armes]] · Catégorie : [[Formules - Combat]]

Force qui repousse la cible.

```text
(Dégâts × fKnockbackDamageMult + fKnockbackDamageBase) × (fKnockbackAgilMult × 50 + fKnockbackAgilBase)
```

- Exemple : Dégâts = 20
- Résultat : **60,0**
- Certitude : lu dans le code
- Fonction : [[sub_141578940]]
- Cheat Engine : `Project76Profile.exe+1578940`
- Appelée par : [[sub_1429832F0]]

## Réglages utilisés

- [[fKnockbackDamageMult]] = 5
- [[fKnockbackDamageBase]] = 0
- [[fKnockbackAgilMult]] = -0,008
- [[fKnockbackAgilBase]] = 1

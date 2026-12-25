---
type: "formule"
role: "Pour une serrure facile. Les autres réglages sont fLockpickBreakAdept, Expert et Master."
calcul: "(fLockpickBreakSkillMult × Compétence + fLockpickBreakSkillBase) × fLockpickBreakApprentice × Mult"
categorie: "Butin et objets"
certitude: "noms supposés"
---
# Résistance d'un crochet

Système : [[Inventaire et objets]] · Catégorie : [[Formules - Butin et objets]]

Pour une serrure facile. Les autres réglages sont fLockpickBreakAdept, Expert et Master.

```text
(fLockpickBreakSkillMult × Compétence + fLockpickBreakSkillBase) × fLockpickBreakApprentice × Mult
```

- Exemple : Compétence = 50, Mult = 1
- Résultat : **2,5**
- Certitude : noms supposés
- Fonction : [[sub_141586960]]
- Cheat Engine : `Project76Profile.exe+1586960`
- Appelée par : [[sub_142EC9830]]

## Réglages utilisés

- [[fLockpickBreakSkillMult]] = 0,005
- [[fLockpickBreakSkillBase]] = 1
- [[fLockpickBreakApprentice]] = 2

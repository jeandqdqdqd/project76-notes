---
type: "formule"
role: "fSweetSpotAverage et fSweetSpotHard donnent les niveaux du milieu."
calcul: "(fLockpickSkillSweetSpotMult × Compétence + fLockpickSkillSweetSpotBase) × Mult × fSweetSpotVeryHard + Crochets cassés × fLockpickBrokenPicksMult"
categorie: "Butin et objets"
certitude: "lu dans le code"
---
# Zone facile, serrure très difficile

Système : [[Inventaire et objets]] · Catégorie : [[Formules - Butin et objets]]

fSweetSpotAverage et fSweetSpotHard donnent les niveaux du milieu.

```text
(fLockpickSkillSweetSpotMult × Compétence + fLockpickSkillSweetSpotBase) × Mult × fSweetSpotVeryHard + Crochets cassés × fLockpickBrokenPicksMult
```

- Exemple : Compétence = 50, Mult = 1, Crochets cassés = 0
- Résultat : **10,0**
- Certitude : lu dans le code
- Fonction : [[sub_141586860]]
- Cheat Engine : `Project76Profile.exe+1586860`
- Appelée par : [[sub_142EC9830]]

## Réglages utilisés

- [[fLockpickSkillSweetSpotMult]] = 0,006
- [[fLockpickSkillSweetSpotBase]] = 0,2
- [[fSweetSpotVeryHard]] = 20
- [[fLockpickBrokenPicksMult]] = 0

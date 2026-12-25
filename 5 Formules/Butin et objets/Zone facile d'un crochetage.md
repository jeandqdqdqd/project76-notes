---
type: "formule"
role: "Serrure facile."
calcul: "(fLockpickSkillSweetSpotMult × Compétence + fLockpickSkillSweetSpotBase) × Mult × fSweetSpotEasy + Crochets cassés × fLockpickBrokenPicksMult"
categorie: "Butin et objets"
certitude: "lu dans le code"
---
# Zone facile d'un crochetage

Système : [[Inventaire et objets]] · Catégorie : [[Formules - Butin et objets]]

Serrure facile.

```text
(fLockpickSkillSweetSpotMult × Compétence + fLockpickSkillSweetSpotBase) × Mult × fSweetSpotEasy + Crochets cassés × fLockpickBrokenPicksMult
```

- Exemple : Compétence = 50, Mult = 1, Crochets cassés = 0
- Résultat : **40,0**
- Certitude : lu dans le code
- Fonction : [[sub_141586860]]
- Cheat Engine : `Project76Profile.exe+1586860`
- Appelée par : [[sub_142EC9830]]

## Réglages utilisés

- [[fLockpickSkillSweetSpotMult]] = 0,006
- [[fLockpickSkillSweetSpotBase]] = 0,2
- [[fSweetSpotEasy]] = 80
- [[fLockpickBrokenPicksMult]] = 0

---
type: "formule"
role: "Zone où la serrure tourne un peu."
calcul: "(fLockpickSkillPartialPickMult × Compétence + fLockpickSkillPartialPickBase) × fPartialPickEasy"
categorie: "Butin et objets"
certitude: "lu dans le code"
---
# Zone partielle d'un crochetage

Système : [[Inventaire et objets]] · Catégorie : [[Formules - Butin et objets]]

Zone où la serrure tourne un peu.

```text
(fLockpickSkillPartialPickMult × Compétence + fLockpickSkillPartialPickBase) × fPartialPickEasy
```

- Exemple : Compétence = 50
- Résultat : **78,75**
- Certitude : lu dans le code
- Fonction : [[sub_1415868F0]]
- Cheat Engine : `Project76Profile.exe+15868F0`
- Appelée par : [[sub_142EC9830]]

## Réglages utilisés

- [[fLockpickSkillPartialPickMult]] = 0,015
- [[fLockpickSkillPartialPickBase]] = 1
- [[fPartialPickEasy]] = 45

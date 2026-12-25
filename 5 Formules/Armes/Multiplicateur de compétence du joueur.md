---
type: "formule"
role: "Multiplie les dégâts selon la compétence de l'arme."
calcul: "(fDamagePCSkillMax - fDamagePCSkillMin) × Compétence × 0,01 + fDamagePCSkillMin"
categorie: "Armes"
certitude: "lu dans le code"
---
# Multiplicateur de compétence du joueur

Système : [[Combat et armes]] · Catégorie : [[Formules - Armes]]

Multiplie les dégâts selon la compétence de l'arme.

```text
(fDamagePCSkillMax - fDamagePCSkillMin) × Compétence × 0,01 + fDamagePCSkillMin
```

- Exemple : Compétence = 100
- Résultat : **1,5**
- Certitude : lu dans le code
- Fonction : [[sub_141576600]]
- Cheat Engine : `Project76Profile.exe+1576600`
- Appelée par : `sub_142B4F470`

## Réglages utilisés

- [[fDamagePCSkillMax]] = 1,5
- [[fDamagePCSkillMin]] = 1

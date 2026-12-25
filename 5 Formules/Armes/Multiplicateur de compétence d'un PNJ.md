---
type: "formule"
role: "Même calcul pour les PNJ."
calcul: "(fDamageSkillMax - fDamageSkillMin) × Compétence × 0,01 + fDamageSkillMin"
categorie: "Armes"
certitude: "lu dans le code"
---
# Multiplicateur de compétence d'un PNJ

Système : [[Combat et armes]] · Catégorie : [[Formules - Armes]]

Même calcul pour les PNJ.

```text
(fDamageSkillMax - fDamageSkillMin) × Compétence × 0,01 + fDamageSkillMin
```

- Exemple : Compétence = 100
- Résultat : **3,0**
- Certitude : lu dans le code
- Fonction : [[sub_141576600]]
- Cheat Engine : `Project76Profile.exe+1576600`
- Appelée par : `sub_142B4F470`

## Réglages utilisés

- [[fDamageSkillMax]] = 3
- [[fDamageSkillMin]] = 1

---
type: "formule"
role: "Capacité du PNJ à te repérer."
calcul: "(fSneakPerceptionSkillMax - fSneakPerceptionSkillMin) × Perception × 0,1 + fSneakPerceptionSkillMin"
categorie: "Discrétion"
certitude: "lu dans le code"
---
# Compétence de perception

Système : [[Discrétion]] · Catégorie : [[Formules - Discrétion]]

Capacité du PNJ à te repérer.

```text
(fSneakPerceptionSkillMax - fSneakPerceptionSkillMin) × Perception × 0,1 + fSneakPerceptionSkillMin
```

- Exemple : Perception = 5
- Résultat : **50,0**
- Certitude : lu dans le code
- Fonction : [[sub_141573910]]
- Cheat Engine : `Project76Profile.exe+1573910`
- Appelée par : [[sub_142905820]]<br>[[sub_142962AA0]]

## Réglages utilisés

- [[fSneakPerceptionSkillMax]] = 90
- [[fSneakPerceptionSkillMin]] = 10

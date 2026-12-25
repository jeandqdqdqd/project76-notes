---
type: "formule"
role: "Retiré de la note de vue : l'ombre t'aide."
calcul: "MAX((iLightLevelMax - Lumière) ÷ iLightLevelMax ; 0) × Compétence discrétion × fSneakSkillMult"
categorie: "Discrétion"
certitude: "lu dans le code"
---
# Bonus d'ombre

Système : [[Discrétion]] · Catégorie : [[Formules - Discrétion]]

Retiré de la note de vue : l'ombre t'aide.

```text
MAX((iLightLevelMax - Lumière) ÷ iLightLevelMax ; 0) × Compétence discrétion × fSneakSkillMult
```

- Exemple : Lumière = 50, Compétence discrétion = 50
- Résultat : **16,6667**
- Certitude : lu dans le code
- Fonction : [[sub_141573B00]]
- Cheat Engine : `Project76Profile.exe+1573B00`
- Appelée par : `sub_1428FC850`<br>[[sub_1428FC900]]<br>`sub_1428FC9F0`<br>[[sub_142905820]]

## Réglages utilisés

- [[iLightLevelMax]] = 150
- [[fSneakSkillMult]] = 0,5

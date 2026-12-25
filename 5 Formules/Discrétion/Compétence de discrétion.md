---
type: "formule"
role: "Compte seulement si le personnage est en mode discret."
calcul: "fSneakAgilitySkillMin + Bonus + (fSneakAgilitySkillMax - fSneakAgilitySkillMin) × Agilité × 0,1"
categorie: "Discrétion"
certitude: "noms supposés"
---
# Compétence de discrétion

Système : [[Discrétion]] · Catégorie : [[Formules - Discrétion]]

Compte seulement si le personnage est en mode discret.

```text
fSneakAgilitySkillMin + Bonus + (fSneakAgilitySkillMax - fSneakAgilitySkillMin) × Agilité × 0,1
```

- Exemple : Bonus = 0, Agilité = 10
- Résultat : **50,0**
- Certitude : noms supposés
- Fonction : [[sub_141573B00]]
- Cheat Engine : `Project76Profile.exe+1573B00`
- Appelée par : `sub_1428FC850`<br>[[sub_1428FC900]]<br>`sub_1428FC9F0`<br>[[sub_142905820]]

## Réglages utilisés

- [[fSneakAgilitySkillMin]] = 0
- [[fSneakAgilitySkillMax]] = 50

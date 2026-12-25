---
type: "formule"
role: "Même calcul pour les PNJ."
calcul: "(fArmorRatingMax - fArmorRatingBase) × Compétence × 0,01 + fArmorRatingBase"
categorie: "Armure et dégâts"
certitude: "lu dans le code"
---
# Efficacité d'une armure, PNJ

Système : [[Combat et armes]] · Catégorie : [[Formules - Armure et dégâts]]

Même calcul pour les PNJ.

```text
(fArmorRatingMax - fArmorRatingBase) × Compétence × 0,01 + fArmorRatingBase
```

- Exemple : Compétence = 100
- Résultat : **2,5**
- Certitude : lu dans le code
- Fonction : [[sub_141577FB0]]
- Cheat Engine : `Project76Profile.exe+1577FB0`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fArmorRatingMax]] = 2,5
- [[fArmorRatingBase]] = 1

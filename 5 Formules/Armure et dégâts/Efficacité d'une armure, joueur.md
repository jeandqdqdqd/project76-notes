---
type: "formule"
role: "Multiplicateur d'armure selon la compétence."
calcul: "(fArmorRatingPCMax - fArmorRatingPCBase) × Compétence × 0,01 + fArmorRatingPCBase"
categorie: "Armure et dégâts"
certitude: "lu dans le code"
---
# Efficacité d'une armure, joueur

Système : [[Combat et armes]] · Catégorie : [[Formules - Armure et dégâts]]

Multiplicateur d'armure selon la compétence.

```text
(fArmorRatingPCMax - fArmorRatingPCBase) × Compétence × 0,01 + fArmorRatingPCBase
```

- Exemple : Compétence = 100
- Résultat : **1,4**
- Certitude : lu dans le code
- Fonction : [[sub_141577FB0]]
- Cheat Engine : `Project76Profile.exe+1577FB0`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fArmorRatingPCMax]] = 1,4
- [[fArmorRatingPCBase]] = 1

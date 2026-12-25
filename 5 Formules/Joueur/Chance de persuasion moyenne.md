---
type: "formule"
role: "Réussite d'un choix de dialogue moyen, en %."
calcul: "MIN(MAX(fAVDCharismaMultMedium × Charisme + fAVDCharismaBaseMedium ; 5) ; 100)"
categorie: "Joueur"
certitude: "lu dans le code"
---
# Chance de persuasion moyenne

Système : [[Joueur]] · Catégorie : [[Formules - Joueur]]

Réussite d'un choix de dialogue moyen, en %.

```text
MIN(MAX(fAVDCharismaMultMedium × Charisme + fAVDCharismaBaseMedium ; 5) ; 100)
```

- Exemple : Charisme = 5
- Résultat : **25,0**
- Certitude : lu dans le code
- Fonction : [[sub_1415744D0]]
- Cheat Engine : `Project76Profile.exe+15744D0`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fAVDCharismaMultMedium]] = 15
- [[fAVDCharismaBaseMedium]] = -50

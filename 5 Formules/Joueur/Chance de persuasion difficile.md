---
type: "formule"
role: "Réussite d'un choix de dialogue difficile, en %."
calcul: "MIN(MAX(fAVDCharismaMultHard × Charisme + fAVDCharismaBaseHard ; 5) ; 100)"
categorie: "Joueur"
certitude: "lu dans le code"
---
# Chance de persuasion difficile

Système : [[Joueur]] · Catégorie : [[Formules - Joueur]]

Réussite d'un choix de dialogue difficile, en %.

```text
MIN(MAX(fAVDCharismaMultHard × Charisme + fAVDCharismaBaseHard ; 5) ; 100)
```

- Exemple : Charisme = 5
- Résultat : **10,0**
- Certitude : lu dans le code
- Fonction : [[sub_1415744D0]]
- Cheat Engine : `Project76Profile.exe+15744D0`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fAVDCharismaMultHard]] = 15
- [[fAVDCharismaBaseHard]] = -65

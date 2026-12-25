---
type: "formule"
role: "Réussite d'un choix de dialogue facile, en %. Des perks peuvent encore la changer."
calcul: "MIN(MAX(fAVDCharismaMultEasy × Charisme + fAVDCharismaBaseEasy ; 5) ; 100)"
categorie: "Joueur"
certitude: "lu dans le code"
---
# Chance de persuasion facile

Système : [[Joueur]] · Catégorie : [[Formules - Joueur]]

Réussite d'un choix de dialogue facile, en %. Des perks peuvent encore la changer.

```text
MIN(MAX(fAVDCharismaMultEasy × Charisme + fAVDCharismaBaseEasy ; 5) ; 100)
```

- Exemple : Charisme = 5
- Résultat : **40,0**
- Certitude : lu dans le code
- Fonction : [[sub_1415744D0]]
- Cheat Engine : `Project76Profile.exe+15744D0`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fAVDCharismaMultEasy]] = 15
- [[fAVDCharismaBaseEasy]] = -35

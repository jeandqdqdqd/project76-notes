---
type: "formule"
role: "Écrit dans fLODFadeOutMultObjects."
calcul: "(fObjectLODMax - fObjectLODMin) × Curseur + fObjectLODMin"
categorie: "Commandes et caméra"
certitude: "lu dans le code"
---
# Distance d'affichage des décors

Système : [[Joueur]] · Catégorie : [[Formules - Commandes et caméra]]

Écrit dans fLODFadeOutMultObjects.

```text
(fObjectLODMax - fObjectLODMin) × Curseur + fObjectLODMin
```

- Exemple : Curseur = 0,5
- Résultat : **18,0**
- Certitude : lu dans le code
- Fonction : [[sub_1420BB090]]
- Cheat Engine : `Project76Profile.exe+20BB090`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fObjectLODMax]] = 30
- [[fObjectLODMin]] = 6

---
type: "formule"
role: "Écrit dans fLODFadeOutMultItems."
calcul: "(fItemLODMax - fItemLODMin) × Curseur + fItemLODMin"
categorie: "Commandes et caméra"
certitude: "lu dans le code"
---
# Distance d'affichage des objets ramassables

Système : [[Joueur]] · Catégorie : [[Formules - Commandes et caméra]]

Écrit dans fLODFadeOutMultItems.

```text
(fItemLODMax - fItemLODMin) × Curseur + fItemLODMin
```

- Exemple : Curseur = 0,5
- Résultat : **6,25**
- Certitude : lu dans le code
- Fonction : [[sub_1420BB090]]
- Cheat Engine : `Project76Profile.exe+20BB090`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fItemLODMax]] = 10
- [[fItemLODMin]] = 2,5

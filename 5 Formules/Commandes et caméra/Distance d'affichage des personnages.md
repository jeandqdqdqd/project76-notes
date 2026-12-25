---
type: "formule"
role: "Écrit dans fLODFadeOutMultActors."
calcul: "(fActorLODMax - fActorLODMin) × Curseur + fActorLODMin"
categorie: "Commandes et caméra"
certitude: "lu dans le code"
---
# Distance d'affichage des personnages

Système : [[Joueur]] · Catégorie : [[Formules - Commandes et caméra]]

Écrit dans fLODFadeOutMultActors.

```text
(fActorLODMax - fActorLODMin) × Curseur + fActorLODMin
```

- Exemple : Curseur = 0,5
- Résultat : **9,75**
- Certitude : lu dans le code
- Fonction : [[sub_1420BB090]]
- Cheat Engine : `Project76Profile.exe+20BB090`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fActorLODMax]] = 15
- [[fActorLODMin]] = 4,5

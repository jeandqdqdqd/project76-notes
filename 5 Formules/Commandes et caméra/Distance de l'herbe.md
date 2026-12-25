---
type: "formule"
role: "Écrit dans fGrassStartFadeDistance."
calcul: "(fGrassMaxStartFadeDistance - fGrassMinStartFadeDistance) × Curseur + fGrassMinStartFadeDistance"
categorie: "Commandes et caméra"
certitude: "lu dans le code"
---
# Distance de l'herbe

Système : [[Joueur]] · Catégorie : [[Formules - Commandes et caméra]]

Écrit dans fGrassStartFadeDistance.

```text
(fGrassMaxStartFadeDistance - fGrassMinStartFadeDistance) × Curseur + fGrassMinStartFadeDistance
```

- Exemple : Curseur = 0,5
- Résultat : **5250,0**
- Certitude : lu dans le code
- Fonction : [[sub_1420BB090]]
- Cheat Engine : `Project76Profile.exe+20BB090`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fGrassMaxStartFadeDistance]] = 7000
- [[fGrassMinStartFadeDistance]] = 3500

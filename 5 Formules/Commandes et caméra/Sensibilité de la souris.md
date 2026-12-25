---
type: "formule"
role: "Même calcul pour la souris."
calcul: "(fMouseHeadingSensitivityMax - fMouseHeadingSensitivityMin) × Curseur + fMouseHeadingSensitivityMin"
categorie: "Commandes et caméra"
certitude: "lu dans le code"
---
# Sensibilité de la souris

Système : [[Joueur]] · Catégorie : [[Formules - Commandes et caméra]]

Même calcul pour la souris.

```text
(fMouseHeadingSensitivityMax - fMouseHeadingSensitivityMin) × Curseur + fMouseHeadingSensitivityMin
```

- Exemple : Curseur = 0,5
- Résultat : **0,035**
- Certitude : lu dans le code
- Fonction : [[sub_1420BB090]]
- Cheat Engine : `Project76Profile.exe+20BB090`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fMouseHeadingSensitivityMax]] = 0,06
- [[fMouseHeadingSensitivityMin]] = 0,01

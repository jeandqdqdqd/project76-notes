---
type: "formule"
role: "Curseur du menu, de 0 à 1."
calcul: "(fGamepadHeadingSensitivityMax - fGamepadHeadingSensitivityMin) × Curseur + fGamepadHeadingSensitivityMin"
categorie: "Commandes et caméra"
certitude: "lu dans le code"
---
# Sensibilité de la manette

Système : [[Joueur]] · Catégorie : [[Formules - Commandes et caméra]]

Curseur du menu, de 0 à 1.

```text
(fGamepadHeadingSensitivityMax - fGamepadHeadingSensitivityMin) × Curseur + fGamepadHeadingSensitivityMin
```

- Exemple : Curseur = 0,5
- Résultat : **1,0**
- Certitude : lu dans le code
- Fonction : [[sub_1420BB090]]
- Cheat Engine : `Project76Profile.exe+20BB090`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fGamepadHeadingSensitivityMax]] = 1,5556
- [[fGamepadHeadingSensitivityMin]] = 0,4445

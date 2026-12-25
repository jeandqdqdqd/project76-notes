---
type: "formule"
role: "Le câble passe si le résultat est de 1 ou moins."
calcul: "Distance ÷ fWorkshopWireMaxLength"
categorie: "Atelier et CAMP"
certitude: "lu dans le code"
---
# Longueur maximum d'un câble

Système : [[CAMP et atelier]] · Catégorie : [[Formules - Atelier et CAMP]]

Le câble passe si le résultat est de 1 ou moins.

```text
Distance ÷ fWorkshopWireMaxLength
```

- Exemple : Distance = 900
- Résultat : **0,8182**
- Certitude : lu dans le code
- Fonction : [[sub_140ECF1B0]]
- Cheat Engine : `Project76Profile.exe+ECF1B0`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fWorkshopWireMaxLength]] = 1100

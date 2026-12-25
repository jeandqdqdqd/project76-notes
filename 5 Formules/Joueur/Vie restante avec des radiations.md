---
type: "formule"
role: "Vie maximum une fois les radiations retirées."
calcul: "MAX(((fLethalRads - Radiations) ÷ fLethalRads) ^ fRadiationHealthCurve × (Vie max - fRadiationHealthMin × Vie max) + fRadiationHealthMin × Vie max ; 0)"
categorie: "Joueur"
certitude: "lu dans le code"
---
# Vie restante avec des radiations

Système : [[Joueur]] · Catégorie : [[Formules - Joueur]]

Vie maximum une fois les radiations retirées.

```text
MAX(((fLethalRads - Radiations) ÷ fLethalRads) ^ fRadiationHealthCurve × (Vie max - fRadiationHealthMin × Vie max) + fRadiationHealthMin × Vie max ; 0)
```

- Exemple : Radiations = 300, Vie max = 250
- Résultat : **175,0**
- Certitude : lu dans le code
- Fonction : [[sub_1415753B0]]
- Cheat Engine : `Project76Profile.exe+15753B0`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fLethalRads]] = 1000
- [[fRadiationHealthCurve]] = 1
- [[fRadiationHealthMin]] = 0

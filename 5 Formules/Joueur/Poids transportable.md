---
type: "formule"
role: "Poids maximum avant surcharge, sans les bonus des perks et objets."
calcul: "fAVDCarryWeightBase + Force × fAVDCarryWeightMult"
categorie: "Joueur"
certitude: "lu dans le code"
---
# Poids transportable

Système : [[Joueur]] · Catégorie : [[Formules - Joueur]]

Poids maximum avant surcharge, sans les bonus des perks et objets.

```text
fAVDCarryWeightBase + Force × fAVDCarryWeightMult
```

- Exemple : Force = 10
- Résultat : **200,0**
- Certitude : lu dans le code
- Fonction : [[sub_141575160]]
- Cheat Engine : `Project76Profile.exe+1575160`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fAVDCarryWeightBase]] = 150
- [[fAVDCarryWeightMult]] = 5

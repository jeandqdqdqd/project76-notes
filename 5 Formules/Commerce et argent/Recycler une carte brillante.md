---
type: "formule"
role: "Même calcul pour une carte brillante."
calcul: "(Rang + 1) × Valeur carte × fPerkCardScrapGlobalValueMult × fPerkCardScrapFoilValueMult"
categorie: "Commerce et argent"
certitude: "noms supposés"
---
# Recycler une carte brillante

Système : [[Commerce et boutique]] · Catégorie : [[Formules - Commerce et argent]]

Même calcul pour une carte brillante.

```text
(Rang + 1) × Valeur carte × fPerkCardScrapGlobalValueMult × fPerkCardScrapFoilValueMult
```

- Exemple : Rang = 0, Valeur carte = 1
- Résultat : **2,0**
- Certitude : noms supposés
- Fonction : [[sub_140FD6D10]]
- Cheat Engine : `Project76Profile.exe+FD6D10`
- Appelée par : `sub_140FD8090`<br>`sub_141B9DF80`<br>`sub_141C02E90`<br>`sub_1420245E0`<br>… (5 en tout)

## Réglages utilisés

- [[fPerkCardScrapGlobalValueMult]] = 2
- [[fPerkCardScrapFoilValueMult]] = 1

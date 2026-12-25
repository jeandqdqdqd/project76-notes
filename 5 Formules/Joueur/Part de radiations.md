---
type: "formule"
role: "Remplissage de la jauge de radiations, de 0 à 1."
calcul: "MIN(MAX(Radiations ÷ fLethalRads ; 0) ; 1)"
categorie: "Joueur"
certitude: "lu dans le code"
---
# Part de radiations

Système : [[Joueur]] · Catégorie : [[Formules - Joueur]]

Remplissage de la jauge de radiations, de 0 à 1.

```text
MIN(MAX(Radiations ÷ fLethalRads ; 0) ; 1)
```

- Exemple : Radiations = 300
- Résultat : **0,3**
- Certitude : lu dans le code
- Fonction : [[sub_141893170]]
- Cheat Engine : `Project76Profile.exe+1893170`
- Appelée par : [[sub_14228D3B0]]<br>[[sub_1422AB020]]<br>`sub_142A41930`

## Réglages utilisés

- [[fLethalRads]] = 1000

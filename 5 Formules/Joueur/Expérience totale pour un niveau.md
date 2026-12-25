---
type: "formule"
role: "Expérience totale pour atteindre ce niveau. Si le jeu a chargé une courbe, elle remplace ce calcul."
calcul: "iXPBase × (Niveau - 1) + iXPBumpBase × 0,5 × (Niveau - 1) × (Niveau - 2)"
categorie: "Joueur"
certitude: "une courbe peut remplacer"
---
# Expérience totale pour un niveau

Système : [[Joueur]] · Catégorie : [[Formules - Joueur]]

Expérience totale pour atteindre ce niveau. Si le jeu a chargé une courbe, elle remplace ce calcul.

```text
iXPBase × (Niveau - 1) + iXPBumpBase × 0,5 × (Niveau - 1) × (Niveau - 2)
```

- Exemple : Niveau = 10
- Résultat : **4500,0**
- Certitude : une courbe peut remplacer
- Fonction : [[sub_1415861F0]]
- Cheat Engine : `Project76Profile.exe+15861F0`
- Appelée par : `sub_14188D2B0`<br>`sub_14188D310`<br>`sub_14188D3D0`<br>`sub_14188D420`<br>… (7 en tout)

## Réglages utilisés

- [[iXPBase]] = 200
- [[iXPBumpBase]] = 75

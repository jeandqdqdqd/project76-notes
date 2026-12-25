---
type: "formule"
role: "Plus l'équipement est lourd, plus tu fais de bruit. Court : 1 = oui."
calcul: "(fSneakEquippedWeightMult × Poids équipé + fSneakEquippedWeightBase) × MAX(Mult bruit ; 0) × (1 + Court × (fSneakRunningMult - 1))"
categorie: "Discrétion"
certitude: "noms supposés"
---
# Bruit des mouvements

Système : [[Discrétion]] · Catégorie : [[Formules - Discrétion]]

Plus l'équipement est lourd, plus tu fais de bruit. Court : 1 = oui.

```text
(fSneakEquippedWeightMult × Poids équipé + fSneakEquippedWeightBase) × MAX(Mult bruit ; 0) × (1 + Court × (fSneakRunningMult - 1))
```

- Exemple : Poids équipé = 30, Mult bruit = 1, Court = 1
- Résultat : **54,0**
- Certitude : noms supposés
- Fonction : [[sub_141573B00]]
- Cheat Engine : `Project76Profile.exe+1573B00`
- Appelée par : `sub_1428FC850`<br>[[sub_1428FC900]]<br>`sub_1428FC9F0`<br>[[sub_142905820]]

## Réglages utilisés

- [[fSneakEquippedWeightMult]] = 0,5
- [[fSneakEquippedWeightBase]] = 12
- [[fSneakRunningMult]] = 2

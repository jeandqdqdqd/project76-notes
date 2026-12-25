---
type: "formule"
role: "Baisse avec la résistance."
calcul: "(100 - MIN(Résistance ; 100)) × fMagicDiseaseTransferMult + fMagicDiseaseTransferBase"
categorie: "Magie et effets"
certitude: "noms supposés"
---
# Transmission d'une maladie

Système : [[Perks, magie et effets]] · Catégorie : [[Formules - Magie et effets]]

Baisse avec la résistance.

```text
(100 - MIN(Résistance ; 100)) × fMagicDiseaseTransferMult + fMagicDiseaseTransferBase
```

- Exemple : Résistance = 20
- Résultat : **80,0**
- Certitude : noms supposés
- Fonction : [[sub_141588450]]
- Cheat Engine : `Project76Profile.exe+1588450`
- Appelée par : [[sub_14297E180]]<br>`sub_14297E9F0`

## Réglages utilisés

- [[fMagicDiseaseTransferMult]] = 1
- [[fMagicDiseaseTransferBase]] = 0

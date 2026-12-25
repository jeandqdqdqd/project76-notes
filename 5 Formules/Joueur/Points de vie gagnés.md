---
type: "formule"
role: "Vie ajoutée au joueur par l'Endurance et le niveau. Avec les valeurs de l'exe, le niveau ne donne rien."
calcul: "(fHealthEnduranceMult × Endurance + fHealthEnduranceOffset) × MAX(Niveau - 1 ; 0) + fAVDHealthStartEndMult × Endurance + fBabylonPlayerHealthOffset"
categorie: "Joueur"
certitude: "lu dans le code"
---
# Points de vie gagnés

Système : [[Joueur]] · Catégorie : [[Formules - Joueur]]

Vie ajoutée au joueur par l'Endurance et le niveau. Avec les valeurs de l'exe, le niveau ne donne rien.

```text
(fHealthEnduranceMult × Endurance + fHealthEnduranceOffset) × MAX(Niveau - 1 ; 0) + fAVDHealthStartEndMult × Endurance + fBabylonPlayerHealthOffset
```

- Exemple : Endurance = 10, Niveau = 50
- Résultat : **50,0**
- Certitude : lu dans le code
- Fonction : [[sub_1415751F0]]
- Cheat Engine : `Project76Profile.exe+15751F0`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fHealthEnduranceMult]] = 0
- [[fHealthEnduranceOffset]] = 0
- [[fAVDHealthStartEndMult]] = 5
- [[fBabylonPlayerHealthOffset]] = 0

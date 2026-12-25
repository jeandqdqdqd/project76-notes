---
type: "formule"
role: "En %, comparée à un tirage de 0 à 99."
calcul: "(Chance arme + iCombatDismemberPartChance) × Multiplicateur"
categorie: "Combat"
certitude: "noms supposés"
---
# Chance d'arracher un membre

Système : [[Combat et armes]] · Catégorie : [[Formules - Combat]]

En %, comparée à un tirage de 0 à 99.

```text
(Chance arme + iCombatDismemberPartChance) × Multiplicateur
```

- Exemple : Chance arme = 0, Multiplicateur = 1
- Résultat : **20,0**
- Certitude : noms supposés
- Fonction : [[sub_141578D90]]
- Cheat Engine : `Project76Profile.exe+1578D90`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[iCombatDismemberPartChance]] = 20

---
type: "formule"
role: "En %, testée avant l'arrachement."
calcul: "(iCombatExplodePartChance + Bonus) × Chance arme × 0,01 × Multiplicateur"
categorie: "Combat"
certitude: "noms supposés"
---
# Chance de faire exploser un membre

Système : [[Combat et armes]] · Catégorie : [[Formules - Combat]]

En %, testée avant l'arrachement.

```text
(iCombatExplodePartChance + Bonus) × Chance arme × 0,01 × Multiplicateur
```

- Exemple : Bonus = 50, Chance arme = 100, Multiplicateur = 1
- Résultat : **50,0**
- Certitude : noms supposés
- Fonction : [[sub_141578D90]]
- Cheat Engine : `Project76Profile.exe+1578D90`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[iCombatExplodePartChance]] = 0

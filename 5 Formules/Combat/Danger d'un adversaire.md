---
type: "formule"
role: "Note qui baisse avec la distance."
calcul: "(1 ÷ (MAX(Distance - fCombatDistanceMin ; 0) × 0,01 + 1)) ^ fCombatDamageScale × ((Valeur 1 - Valeur 2) × fCombatVulnerabilityMod + Force ennemi ÷ Force perso × fCombatRelativeDamageMod)"
categorie: "Combat"
certitude: "noms supposés"
---
# Danger d'un adversaire

Système : [[Combat et armes]] · Catégorie : [[Formules - Combat]]

Note qui baisse avec la distance.

```text
(1 ÷ (MAX(Distance - fCombatDistanceMin ; 0) × 0,01 + 1)) ^ fCombatDamageScale × ((Valeur 1 - Valeur 2) × fCombatVulnerabilityMod + Force ennemi ÷ Force perso × fCombatRelativeDamageMod)
```

- Exemple : Distance = 500, Valeur 1 = 1, Valeur 2 = 0,5, Force ennemi = 20, Force perso = 10
- Résultat : **141,4567**
- Certitude : noms supposés
- Fonction : [[sub_141578CA0]]
- Cheat Engine : `Project76Profile.exe+1578CA0`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fCombatDistanceMin]] = 400
- [[fCombatDamageScale]] = 0,5
- [[fCombatVulnerabilityMod]] = 0,1
- [[fCombatRelativeDamageMod]] = 100

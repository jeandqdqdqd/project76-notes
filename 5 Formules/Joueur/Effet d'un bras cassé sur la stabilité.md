---
type: "formule"
role: "Stabilité de visée après blessure."
calcul: "MIN(MAX(Bras cassés × fAimStabilityCrippledArmPenalty + Stabilité ; 0) ; 1)"
categorie: "Joueur"
certitude: "noms supposés"
---
# Effet d'un bras cassé sur la stabilité

Système : [[Joueur]] · Catégorie : [[Formules - Joueur]]

Stabilité de visée après blessure.

```text
MIN(MAX(Bras cassés × fAimStabilityCrippledArmPenalty + Stabilité ; 0) ; 1)
```

- Exemple : Bras cassés = 1, Stabilité = 0,8
- Résultat : **0,6**
- Certitude : noms supposés
- Fonction : [[sub_1415799E0]]
- Cheat Engine : `Project76Profile.exe+15799E0`
- Appelée par : [[sub_142971800]]

## Réglages utilisés

- [[fAimStabilityCrippledArmPenalty]] = -0,2

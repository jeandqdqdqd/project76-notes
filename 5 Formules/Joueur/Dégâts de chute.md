---
type: "formule"
role: "Rien sous la hauteur minimum, puis les dégâts montent de plus en plus vite. bFallDamageEnabled coupe tout."
calcul: "(MAX(Hauteur - fJumpFallHeightMin × Facteur ; 0) × fJumpFallHeightMult) ^ fJumpFallHeightExponent"
categorie: "Joueur"
certitude: "lu dans le code"
---
# Dégâts de chute

Système : [[Joueur]] · Catégorie : [[Formules - Joueur]]

Rien sous la hauteur minimum, puis les dégâts montent de plus en plus vite. bFallDamageEnabled coupe tout.

```text
(MAX(Hauteur - fJumpFallHeightMin × Facteur ; 0) × fJumpFallHeightMult) ^ fJumpFallHeightExponent
```

- Exemple : Hauteur = 1000, Facteur = 1
- Résultat : **138,62**
- Certitude : lu dans le code
- Fonction : [[sub_142967570]]
- Cheat Engine : `Project76Profile.exe+2967570`
- Appelée par : [[sub_142917940]]<br>`sub_142917FA0`

## Réglages utilisés

- [[fJumpFallHeightMin]] = 700
- [[fJumpFallHeightMult]] = 0,1
- [[fJumpFallHeightExponent]] = 1,45

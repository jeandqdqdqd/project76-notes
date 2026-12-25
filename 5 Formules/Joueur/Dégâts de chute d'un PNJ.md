---
type: "formule"
role: "Même calcul avec les réglages des PNJ."
calcul: "(MAX(Hauteur - fJumpFallHeightMinNPC × Facteur ; 0) × fJumpFallHeightMultNPC) ^ fJumpFallHeightExponentNPC"
categorie: "Joueur"
certitude: "lu dans le code"
---
# Dégâts de chute d'un PNJ

Système : [[Joueur]] · Catégorie : [[Formules - Joueur]]

Même calcul avec les réglages des PNJ.

```text
(MAX(Hauteur - fJumpFallHeightMinNPC × Facteur ; 0) × fJumpFallHeightMultNPC) ^ fJumpFallHeightExponentNPC
```

- Exemple : Hauteur = 1000, Facteur = 1
- Résultat : **744,0437**
- Certitude : lu dans le code
- Fonction : [[sub_142967570]]
- Cheat Engine : `Project76Profile.exe+2967570`
- Appelée par : [[sub_142917940]]<br>`sub_142917FA0`

## Réglages utilisés

- [[fJumpFallHeightMinNPC]] = 450
- [[fJumpFallHeightMultNPC]] = 0,1
- [[fJumpFallHeightExponentNPC]] = 1,65

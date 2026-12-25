---
type: "formule"
role: "Pour le joueur."
calcul: "(1 - (fMagicCasterPCSkillCostBase × Compétence) ^ fMagicPCSkillCostScale) × fMagicCasterPCSkillCostMult × Coût"
categorie: "Magie et effets"
certitude: "lu dans le code"
---
# Réduction du coût par la compétence

Système : [[Perks, magie et effets]] · Catégorie : [[Formules - Magie et effets]]

Pour le joueur.

```text
(1 - (fMagicCasterPCSkillCostBase × Compétence) ^ fMagicPCSkillCostScale) × fMagicCasterPCSkillCostMult × Coût
```

- Exemple : Compétence = 50, Coût = 100
- Résultat : **74,1184**
- Certitude : lu dans le code
- Fonction : [[sub_1415881E0]]
- Cheat Engine : `Project76Profile.exe+15881E0`
- Appelée par : `sub_140B8FD80`<br>`sub_140B9F450`

## Réglages utilisés

- [[fMagicCasterPCSkillCostBase]] = 0,0025
- [[fMagicPCSkillCostScale]] = 0,65
- [[fMagicCasterPCSkillCostMult]] = 1

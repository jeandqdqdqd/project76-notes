---
type: "formule"
role: "Au-delà de cet angle, en degrés, le PNJ ne voit pas la menace."
calcul: "fCombatThreatViewCone × 0,5"
categorie: "Combat"
certitude: "lu dans le code"
---
# Demi-angle de vue d'une menace

Système : [[Combat et armes]] · Catégorie : [[Formules - Combat]]

Au-delà de cet angle, en degrés, le PNJ ne voit pas la menace.

```text
fCombatThreatViewCone × 0,5
```

- Exemple : Rien à choisir
- Résultat : **60,0**
- Certitude : lu dans le code
- Fonction : [[sub_142C8BEE0]]
- Cheat Engine : `Project76Profile.exe+2C8BEE0`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fCombatThreatViewCone]] = 120

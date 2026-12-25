---
type: "formule"
role: "Place prise dans le budget. Les armures, potions et holobandes ont leur propre réglage."
calcul: "MAX((fDecorateCost + fWorkshopBudgetDisplayTypeWeapon) × MAX(Valeur objet ; 0) ; 0)"
categorie: "Atelier et CAMP"
certitude: "noms supposés"
---
# Budget d'une arme exposée

Système : [[CAMP et atelier]] · Catégorie : [[Formules - Atelier et CAMP]]

Place prise dans le budget. Les armures, potions et holobandes ont leur propre réglage.

```text
MAX((fDecorateCost + fWorkshopBudgetDisplayTypeWeapon) × MAX(Valeur objet ; 0) ; 0)
```

- Exemple : Valeur objet = 5
- Résultat : **15,0**
- Certitude : noms supposés
- Fonction : [[sub_140EFD360]]
- Cheat Engine : `Project76Profile.exe+EFD360`
- Appelée par : Aucun appel direct trouvé

## Réglages utilisés

- [[fDecorateCost]] = 1
- [[fWorkshopBudgetDisplayTypeWeapon]] = 2

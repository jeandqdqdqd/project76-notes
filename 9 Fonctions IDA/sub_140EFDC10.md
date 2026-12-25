---
type: "fonction IDA"
adresse: "0x140EFDC10"
cheat_engine: "Project76Profile.exe+EFDC10"
categorie: "Atelier et CAMP"
reglages: 5
explique: "Non"
---
# sub\_140EFDC10

- IDA : `0x140EFDC10` (touche **G**)
- Cheat Engine : `Project76Profile.exe+EFDC10`
- Catégorie supposée : Atelier et CAMP

## Réglages lus

- [[fDecorateCost]]
- [[fWorkshopBudgetDisplayTypeArmor]]
- [[fWorkshopBudgetDisplayTypeHolotape]]
- [[fWorkshopBudgetDisplayTypePotion]]
- [[fWorkshopBudgetDisplayTypeWeapon]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
case '(': v5 = fDecorateCost + fWorkshopBudgetDisplayTypeArmor;
case '9': v5 = fDecorateCost + fWorkshopBudgetDisplayTypeWeapon;
case '?': v5 = fDecorateCost + fWorkshopBudgetDisplayTypePotion;
case 'B': v5 = fDecorateCost + fWorkshopBudgetDisplayTypeHolotape;
```

Valeurs des réglages dans l’exe :

- [[fDecorateCost]] = 1
- [[fWorkshopBudgetDisplayTypeArmor]] = 1
- [[fWorkshopBudgetDisplayTypeWeapon]] = 2
- [[fWorkshopBudgetDisplayTypePotion]] = 0
- [[fWorkshopBudgetDisplayTypeHolotape]] = 1

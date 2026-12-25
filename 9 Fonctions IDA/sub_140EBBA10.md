---
type: "fonction IDA"
adresse: "0x140EBBA10"
cheat_engine: "Project76Profile.exe+EBBA10"
categorie: "Atelier et CAMP"
reglages: 7
explique: "Non"
---
# sub\_140EBBA10

- IDA : `0x140EBBA10` (touche **G**)
- Cheat Engine : `Project76Profile.exe+EBBA10`
- Catégorie supposée : Atelier et CAMP

## Réglages lus

- `bWorkshopDisableAutomaticBudgetModifiers:Workshop`
- [[fWorkshopBudgetBaseCost]]
- [[fWorkshopBudgetCategoryActor]]
- `fWorkshopBudgetCategoryContainer`
- [[fWorkshopBudgetCategoryNavmesh]]
- [[fWorkshopBudgetLightCost]]
- [[fWorkshopBudgetSplineCost]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( a2 != 0 ) *(_DWORD *)(a2 + 60) = fWorkshopBudgetSplineCost;
if ( a2 != 0 ) *(_DWORD *)(a2 + 40) = fWorkshopBudgetBaseCost;
v4 = v4 + fWorkshopBudgetCategoryActor;
if ( a2 != 0 ) *(_DWORD *)(a2 + 44) = fWorkshopBudgetCategoryActor;
v4 = v4 + fWorkshopBudgetLightCost;
if ( a2 != 0 ) *(_DWORD *)(a2 + 48) = fWorkshopBudgetLightCost;
v4 = v4 + fWorkshopBudgetCategoryNavmesh;
if ( a2 != 0 ) *(_DWORD *)(a2 + 56) = fWorkshopBudgetCategoryNavmesh;
```

Valeurs des réglages dans l’exe :

- [[fWorkshopBudgetSplineCost]] = 0.25
- [[fWorkshopBudgetBaseCost]] = 1
- [[fWorkshopBudgetCategoryActor]] = 9
- [[fWorkshopBudgetLightCost]] = 1
- [[fWorkshopBudgetCategoryNavmesh]] = 2

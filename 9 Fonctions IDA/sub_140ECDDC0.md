---
type: "fonction IDA"
adresse: "0x140ECDDC0"
cheat_engine: "Project76Profile.exe+ECDDC0"
categorie: "Atelier et CAMP"
reglages: 1
explique: "Non"
---
# sub\_140ECDDC0

- IDA : `0x140ECDDC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+ECDDC0`
- Catégorie supposée : Atelier et CAMP

## Réglages lus

- [[uWorkshopMenuBlueprintBudget]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( v3 != 0 || (((v35 - v36) >> 3) + dword_14855C418) <= uWorkshopMenuBlueprintBudget ) {
```

Valeurs des réglages dans l’exe :

- [[uWorkshopMenuBlueprintBudget]] = 50

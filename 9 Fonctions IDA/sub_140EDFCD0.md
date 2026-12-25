---
type: "fonction IDA"
adresse: "0x140EDFCD0"
cheat_engine: "Project76Profile.exe+EDFCD0"
categorie: "Atelier et CAMP"
reglages: 4
explique: "Non"
---
# sub\_140EDFCD0

- IDA : `0x140EDFCD0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+EDFCD0`
- Catégorie supposée : Atelier et CAMP

## Réglages lus

- `bClientBlueprintSupportUseHavok:Workshop`
- [[fWorkshopMinimumBoundHeight|fWorkshopMinimumBoundHeight:Workshop]]
- [[fWorkshopSupportedItemRayCastLength|fWorkshopSupportedItemRayCastLength:Workshop]]
- [[fWorkshopSupportedItemRayCastStart|fWorkshopSupportedItemRayCastStart:Workshop]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( (v66.m128_f32[0] - (v205 - v68)) < fWorkshopMinimumBoundHeight ) {
v77.m128_f32[0] = (v205 - v68) + fWorkshopMinimumBoundHeight;
v95 = fWorkshopSupportedItemRayCastStart + v66.m128_f32[0];
v96 = v67 - fWorkshopSupportedItemRayCastLength;
```

Valeurs des réglages dans l’exe :

- [[fWorkshopMinimumBoundHeight]] = 32
- [[fWorkshopSupportedItemRayCastStart]] = 16
- [[fWorkshopSupportedItemRayCastLength]] = 48

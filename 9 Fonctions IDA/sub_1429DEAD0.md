---
type: "fonction IDA"
adresse: "0x1429DEAD0"
cheat_engine: "Project76Profile.exe+29DEAD0"
categorie: "PNJ et IA"
reglages: 4
explique: "Non"
---
# sub\_1429DEAD0

- IDA : `0x1429DEAD0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+29DEAD0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fAIDistanceRadiusMinLocation]]
- [[fAIMoveDistanceToRecalcFollowPath]]
- [[fFurnitureMarkerAngleTolerance]]
- [[fHeadingMarkerAngleTolerance]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( ((((*v45 - *(float *)(a2 + 112)) * (*v45 - *(float *)(a2 + 112))) + ((v45[1] - *(float *)(a2 + 116)) * (v45[1] - *(float *)(a2 + 116)))) + ((v45[2] - *(float *)(a2 + 120)) * (v45[2] - *(float *)(a2 + 120)))) <= (fAIDistanceRadiusMinLocation * fAIDistanceRadiusMinLocation) ) v166 = 1;
```

Valeurs des réglages dans l’exe :

- [[fAIDistanceRadiusMinLocation]] = 100

---
type: "fonction IDA"
adresse: "0x1428BDCA0"
cheat_engine: "Project76Profile.exe+28BDCA0"
categorie: "PNJ et IA"
reglages: 2
explique: "Non"
---
# sub\_1428BDCA0

- IDA : `0x1428BDCA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+28BDCA0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fAIMaxHeadTrackDistanceFromPC]]
- [[fAIMaxLargeCreatureHeadTrackDistance]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( *(_DWORD *)(*(_QWORD *)(a1 + 2184) + 564LL) == 3 ) v5 = fAIMaxLargeCreatureHeadTrackDistance;
```

Valeurs des réglages dans l’exe :

- [[fAIMaxLargeCreatureHeadTrackDistance]] = 12000

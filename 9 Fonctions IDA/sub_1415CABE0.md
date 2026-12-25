---
type: "fonction IDA"
adresse: "0x1415CABE0"
cheat_engine: "Project76Profile.exe+15CABE0"
categorie: "Technique et tests"
reglages: 3
explique: "Non"
---
# sub\_1415CABE0

- IDA : `0x1415CABE0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+15CABE0`
- Catégorie supposée : Technique et tests

## Réglages lus

- [[iEnumRefsAllowedPerFrame|iEnumRefsAllowedPerFrame:General]]
- [[iPathRequestsAllowedPerFrame|iPathRequestsAllowedPerFrame:Pathfinding]]
- [[iUpdateDetectionsAllowedPerFrame|iUpdateDetectionsAllowedPerFrame:General]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(_DWORD *)(a1 + 8) = iPathRequestsAllowedPerFrame;
*(_DWORD *)(a1 + 32) = iEnumRefsAllowedPerFrame;
*(_DWORD *)(a1 + 48) = iUpdateDetectionsAllowedPerFrame;
```

Valeurs des réglages dans l’exe :

- [[iPathRequestsAllowedPerFrame]] = 2
- [[iEnumRefsAllowedPerFrame]] = 1
- [[iUpdateDetectionsAllowedPerFrame]] = 10000

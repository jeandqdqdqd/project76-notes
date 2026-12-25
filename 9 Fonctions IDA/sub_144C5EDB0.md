---
type: "fonction IDA"
adresse: "0x144C5EDB0"
cheat_engine: "Project76Profile.exe+4C5EDB0"
categorie: "Déplacement des PNJ"
reglages: 4
explique: "Non"
---
# sub\_144C5EDB0

- IDA : `0x144C5EDB0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+4C5EDB0`
- Catégorie supposée : Déplacement des PNJ

## Réglages lus

- `bShouldTurnBackToPathDuringFollow:Pathfinding`
- `fRotateTowardsPathThreshold:Pathfinding`
- [[fShortPathRadiusMult|fShortPathRadiusMult:Pathfinding]]
- `uiMaxFailedUpdatesWaitingForPath:Pathfinding`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( (v18 == 4 || v18 == 13) && s01515EA(a1 - 24, &v60, (char *)&v51 + 1, &v51) != 0 && v52 >= (*(float *)(*v7 + 224) * fShortPathRadiusMult) ) {
if ( s010ABA4(*(_QWORD *)(a1 - 8)) != 0 && (*(unsigned __int8 (__fastcall **)(__int64, float *))(*(_QWORD *)(a1 + 16) + 144LL))(a1 + 16, &v53) != 0 && v53 < (*(float *)(*v7 + 224) * fShortPathRadiusMult) ) {
```

Valeurs des réglages dans l’exe :

- [[fShortPathRadiusMult]] = 2

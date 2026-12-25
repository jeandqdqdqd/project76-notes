---
type: "fonction IDA"
adresse: "0x144BDBA10"
cheat_engine: "Project76Profile.exe+4BDBA10"
categorie: "Déplacement des PNJ"
reglages: 4
explique: "Non"
---
# sub\_144BDBA10

- IDA : `0x144BDBA10` (touche **G**)
- Cheat Engine : `Project76Profile.exe+4BDBA10`
- Catégorie supposée : Déplacement des PNJ

## Réglages lus

- `bCancelWaitingOnHavokTask:Pathfinding`
- `bCancelWaitingOnHavokTaskBecauseExpired:Pathfinding`
- `bIgnoreExpiredPathingRequests:Pathfinding`
- [[uHavokTaskStaleTimeoutMs|uHavokTaskStaleTimeoutMs:Pathfinding]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
LABEL_22: if ( uHavokTaskStaleTimeoutMs != 0 && (v24 = *a3, **(_QWORD **)(a1 + 8) - *((_QWORD *)v24 + 14) > uHavokTaskStaleTimeoutMs) ) {
```

Valeurs des réglages dans l’exe :

- [[uHavokTaskStaleTimeoutMs]] = 5000

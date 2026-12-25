---
type: "fonction IDA"
adresse: "0x142AC0CC0"
cheat_engine: "Project76Profile.exe+2AC0CC0"
categorie: "Déplacement des PNJ"
reglages: 1
explique: "Non"
---
# sub\_142AC0CC0

- IDA : `0x142AC0CC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2AC0CC0`
- Catégorie supposée : Déplacement des PNJ

## Réglages lus

- [[fMaxSpeedPercentageDifferenceToAttemptFootSync|fMaxSpeedPercentageDifferenceToAttemptFootSync:Pathfinding]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( fabs(a2 - v16) < (fMaxSpeedPercentageDifferenceToAttemptFootSync * a2) && s007BA85(*(_QWORD *)(a1 + 96) + 64LL, v18) != 0 ) {
```

Valeurs des réglages dans l’exe :

- [[fMaxSpeedPercentageDifferenceToAttemptFootSync]] = 0.05

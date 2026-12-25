---
type: "fonction IDA"
adresse: "0x142A0FCF0"
cheat_engine: "Project76Profile.exe+2A0FCF0"
categorie: "Déplacement des PNJ"
reglages: 1
explique: "Non"
---
# sub\_142A0FCF0

- IDA : `0x142A0FCF0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2A0FCF0`
- Catégorie supposée : Déplacement des PNJ

## Réglages lus

- [[fMovementBlockedTimer|fMovementBlockedTimer:Pathfinding]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( fabs(s0005B5A(qword_148536AD0) - v6) >= fMovementBlockedTimer ) {
```

Valeurs des réglages dans l’exe :

- [[fMovementBlockedTimer]] = 0.005

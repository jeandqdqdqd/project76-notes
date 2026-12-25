---
type: "fonction IDA"
adresse: "0x142BDF3C0"
cheat_engine: "Project76Profile.exe+2BDF3C0"
categorie: "PNJ et IA"
reglages: 1
explique: "Non"
---
# sub\_142BDF3C0

- IDA : `0x142BDF3C0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2BDF3C0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatRangedDistance]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( *(float *)(*(_QWORD *)(v5 + 88) + 452LL) < fCombatRangedDistance ) {
```

Valeurs des réglages dans l’exe :

- [[fCombatRangedDistance]] = 1024

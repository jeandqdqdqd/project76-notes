---
type: "fonction IDA"
adresse: "0x142CE0FB0"
cheat_engine: "Project76Profile.exe+2CE0FB0"
categorie: "PNJ et IA"
reglages: 1
explique: "Non"
---
# sub\_142CE0FB0

- IDA : `0x142CE0FB0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2CE0FB0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatRangedDistance]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v20 = fCombatRangedDistance - v16;
if ( (fCombatRangedDistance - v16) > 0.0 ) {
```

Valeurs des réglages dans l’exe :

- [[fCombatRangedDistance]] = 1024

---
type: "fonction IDA"
adresse: "0x142CE1DE0"
cheat_engine: "Project76Profile.exe+2CE1DE0"
categorie: "PNJ et IA"
reglages: 3
explique: "Non"
---
# sub\_142CE1DE0

- IDA : `0x142CE1DE0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2CE1DE0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatAnticipateTime]]
- [[fCombatCircleDistanceMax]]
- `fCombatCircleMinDistanceMult`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( v14 <= (fCombatCircleDistanceMax + *(float *)(v16 + 448)) ) {
```

Valeurs des réglages dans l’exe :

- [[fCombatCircleDistanceMax]] = 1024

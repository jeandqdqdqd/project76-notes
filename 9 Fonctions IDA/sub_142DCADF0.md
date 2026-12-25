---
type: "fonction IDA"
adresse: "0x142DCADF0"
cheat_engine: "Project76Profile.exe+2DCADF0"
categorie: "PNJ et IA"
reglages: 4
explique: "Non"
---
# sub\_142DCADF0

- IDA : `0x142DCADF0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2DCADF0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- `fCombatCoverChangePositionRadius`
- `fCombatCoverChangePositionSearchDistanceMin`
- `fCombatCoverChangePositionSearchDistanceMult`
- [[fCombatCoverMinimumRangeSize]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( (v19 - v20) >= fCombatCoverMinimumRangeSize ) {
```

Valeurs des réglages dans l’exe :

- [[fCombatCoverMinimumRangeSize]] = 128

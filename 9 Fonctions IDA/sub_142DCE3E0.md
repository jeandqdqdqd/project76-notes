---
type: "fonction IDA"
adresse: "0x142DCE3E0"
cheat_engine: "Project76Profile.exe+2DCE3E0"
categorie: "PNJ et IA"
reglages: 2
explique: "Non"
---
# sub\_142DCE3E0

- IDA : `0x142DCE3E0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2DCE3E0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatCoverChangeDirectionAngle]]
- `fCombatCoverChangeDirectionWaitTime`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( (s001442F(*v9 + 16, *v9 + v14, &v28) * v13) <= (fCombatCoverChangeDirectionAngle * 0.017453292) ) goto LABEL_37;
```

Valeurs des réglages dans l’exe :

- [[fCombatCoverChangeDirectionAngle]] = 10

---
type: "fonction IDA"
adresse: "0x1416FEFF0"
cheat_engine: "Project76Profile.exe+16FEFF0"
categorie: "PNJ et IA"
reglages: 1
explique: "Non"
---
# sub\_1416FEFF0

- IDA : `0x1416FEFF0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+16FEFF0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatFlyingGroundAttackSearchMul]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v23 = fminf(fCombatFlyingGroundAttackSearchMul * *(float *)(v8 + 224), v19);
```

Valeurs des réglages dans l’exe :

- [[fCombatFlyingGroundAttackSearchMul]] = 3

---
type: "fonction IDA"
adresse: "0x140F3ABB0"
cheat_engine: "Project76Profile.exe+F3ABB0"
categorie: "Commandes"
reglages: 4
explique: "Non"
---
# sub\_140F3ABB0

- IDA : `0x140F3ABB0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+F3ABB0`
- Catégorie supposée : Commandes

## Réglages lus

- [[fAccelerationDampeningMult|fAccelerationDampeningMult:Controls]]
- `fDefaultAngleThreshold:Controls`
- `fDefaultWalkSpeedPercentageThreshold:Controls`
- `fThirdPersonAngularAccelerationMult:Controls`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( (*(unsigned __int8 (__fastcall **)(__int64))(*(_QWORD *)v13 + 64LL))(v13) != 0 && v56 >= v81 && v50 >= v81 ) v83 = v83 * fAccelerationDampeningMult;
```

Valeurs des réglages dans l’exe :

- [[fAccelerationDampeningMult]] = 1

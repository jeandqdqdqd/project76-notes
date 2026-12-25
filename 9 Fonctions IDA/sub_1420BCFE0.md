---
type: "fonction IDA"
adresse: "0x1420BCFE0"
cheat_engine: "Project76Profile.exe+20BCFE0"
categorie: "Commandes"
reglages: 12
explique: "Non"
---
# sub\_1420BCFE0

- IDA : `0x1420BCFE0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+20BCFE0`
- Catégorie supposée : Commandes

## Réglages lus

- `bGamepadEnable:General`
- [[fGamepadHeadingSensitivity|fGamepadHeadingSensitivity:Controls]]
- [[fGamepadHeadingSensitivityMax|fGamepadHeadingSensitivityMax:Controls]]
- [[fGamepadHeadingSensitivityMin|fGamepadHeadingSensitivityMin:Controls]]
- [[fGamepadHeadingSensitivityXDefault|fGamepadHeadingSensitivityXDefault:Controls]]
- [[fGamepadHeadingSensitivityY|fGamepadHeadingSensitivityY:Controls]]
- [[fGamepadHeadingSensitivityYDefault|fGamepadHeadingSensitivityYDefault:Controls]]
- [[fMouseHeadingSensitivity|fMouseHeadingSensitivity:Controls]]
- `fMouseHeadingSensitivityDefault:Controls`
- [[fMouseHeadingSensitivityMax|fMouseHeadingSensitivityMax:Controls]]
- [[fMouseHeadingSensitivityMin|fMouseHeadingSensitivityMin:Controls]]
- [[fMouseHeadingSensitivityY|fMouseHeadingSensitivityY:Controls]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v13 = fminf( fmaxf( (fGamepadHeadingSensitivityY - fGamepadHeadingSensitivityMin) / (fGamepadHeadingSensitivityMax - fGamepadHeadingSensitivityMin), 0.0), 1.0);
v15 = fminf( fmaxf( (fMouseHeadingSensitivityY - fMouseHeadingSensitivityMin) / (fMouseHeadingSensitivityMax - fMouseHeadingSensitivityMin), 0.0), 1.0);
v10 = fminf( fmaxf( (fMouseHeadingSensitivity - fMouseHeadingSensitivityMin) / (fMouseHeadingSensitivityMax - fMouseHeadingSensitivityMin), 0.0), 1.0);
v5 = fminf( fmaxf( (fGamepadHeadingSensitivity - fGamepadHeadingSensitivityMin) / (fGamepadHeadingSensitivityMax - fGamepadHeadingSensitivityMin), 0.0), 1.0);
```

Valeurs des réglages dans l’exe :

- [[fGamepadHeadingSensitivityY]] = 0.6
- [[fGamepadHeadingSensitivityMin]] = 0.4445
- [[fGamepadHeadingSensitivityMax]] = 1.5556
- [[fMouseHeadingSensitivityY]] = 0.03
- [[fMouseHeadingSensitivityMin]] = 0.01
- [[fMouseHeadingSensitivityMax]] = 0.06
- [[fMouseHeadingSensitivity]] = 0.03
- [[fGamepadHeadingSensitivity]] = 0.6667

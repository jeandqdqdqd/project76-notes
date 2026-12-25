---
type: "fonction IDA"
adresse: "0x142AD8CD0"
cheat_engine: "Project76Profile.exe+2AD8CD0"
categorie: "Commandes"
reglages: 23
explique: "Oui"
---
# sub\_142AD8CD0

- IDA : `0x142AD8CD0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2AD8CD0`
- Catégorie supposée : Commandes

## Réglages lus

- `bInvertXValues:Controls`
- `bInvertYValues:Controls`
- `fDialogueMenuControlMult:Controls`
- [[fGamepadHeadingSensitivity|fGamepadHeadingSensitivity:Controls]]
- [[fGamepadHeadingSensitivityXDefault|fGamepadHeadingSensitivityXDefault:Controls]]
- [[fGamepadHeadingSensitivityY|fGamepadHeadingSensitivityY:Controls]]
- [[fGamepadHeadingSensitivityYDefault|fGamepadHeadingSensitivityYDefault:Controls]]
- [[fGamepadLookAccelPitchMult|fGamepadLookAccelPitchMult:Controls]]
- [[fGamepadLookAccelSec|fGamepadLookAccelSec:Controls]]
- [[fGamepadLookAccelYawMult|fGamepadLookAccelYawMult:Controls]]
- [[fGamepadLookMultExponent|fGamepadLookMultExponent:Controls]]
- `fHorseHeadingMovementMult:Controls`
- [[fLookCurveSensitivityThreshold|fLookCurveSensitivityThreshold:Controls]]
- [[fLookGraphCoefficient1|fLookGraphCoefficient1:Controls]]
- [[fLookGraphCoefficient2|fLookGraphCoefficient2:Controls]]
- [[fLookGraphCoefficient3|fLookGraphCoefficient3:Controls]]
- [[fLookGraphCoefficient4|fLookGraphCoefficient4:Controls]]
- [[fLookSnapToAxisStrength|fLookSnapToAxisStrength:Controls]]
- `fMouseHeadingNormalizeMax:Controls`
- [[fMouseHeadingSensitivity|fMouseHeadingSensitivity:Controls]]
- [[fMouseHeadingSensitivityY|fMouseHeadingSensitivityY:Controls]]
- [[fMouseHeadingXScale|fMouseHeadingXScale:Controls]]
- [[fMouseHeadingYScale|fMouseHeadingYScale:Controls]]

## Formules

- [[Courbe du stick]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v10 = 1.0 / fLookSnapToAxisStrength;
v20 = ((fLookGraphCoefficient2 * (v18 * v18)) + (fLookGraphCoefficient1 * v18)) + (((fLookGraphCoefficient4 * (v18 * v18)) + (fLookGraphCoefficient3 * v18)) * (v18 * v18));
v23 = powf(v18, fGamepadLookMultExponent);
v28 = fGamepadHeadingSensitivityYDefault / fGamepadHeadingSensitivityY;
v29 = fGamepadLookAccelSec * (fGamepadHeadingSensitivityYDefault / fGamepadHeadingSensitivityY);
v25 = (((fmaxf( fGamepadLookAccelYawMult * (fGamepadHeadingSensitivityXDefault / fGamepadHeadingSensitivity), 1.0) - 1.0) * (fminf( v27, fGamepadLookAccelSec * (fGamepadHeadingSensitivityXDefault / fGamepadHeadingSensitivity)) / (fGamepadLookAccelSec * (fGamepadHeadingSensitivityXDefault / fGamepadHeadingSensitivity)))) + 1.0) * v21;
v26 = (((fmaxf(fGamepadLookAccelPitchMult * v28, 1.0) - 1.0) * (fminf(*(float *)(*(_QWORD *)(a1 + 648) + 32LL), v29) / v29)) + 1.0) * v22;
v30 = fminf( fmaxf((v19 - fLookCurveSensitivityThreshold) / (1.0 - fLookCurveSensitivityThreshold), 0.0), 1.0);
v25 = (((fGamepadHeadingSensitivity - 1.0) * v30) + 1.0) * v25;
v26 = (((fGamepadHeadingSensitivityY - 1.0) * v30) + 1.0) * v26;
*a2 = ((fMouseHeadingSensitivity * fMouseHeadingXScale) / dword_1489F4B6C) * *a2;
a2[1] = ((fMouseHeadingSensitivityY * fMouseHeadingYScale) / dword_1489F4B6C) * a2[1];
```

Valeurs des réglages dans l’exe :

- [[fLookSnapToAxisStrength]] = 0.15
- [[fLookGraphCoefficient2]] = -0.382666
- [[fLookGraphCoefficient1]] = 0.115141
- [[fLookGraphCoefficient4]] = -0.754499
- [[fLookGraphCoefficient3]] = 2.02865
- [[fGamepadLookMultExponent]] = 0
- [[fGamepadHeadingSensitivityYDefault]] = 0.600048
- [[fGamepadHeadingSensitivityY]] = 0.6
- [[fGamepadLookAccelSec]] = 1.4
- [[fGamepadLookAccelYawMult]] = 3
- [[fGamepadHeadingSensitivityXDefault]] = 0.66672
- [[fGamepadHeadingSensitivity]] = 0.6667
- [[fGamepadLookAccelPitchMult]] = 3
- [[fLookCurveSensitivityThreshold]] = 0.1
- [[fMouseHeadingSensitivity]] = 0.03
- [[fMouseHeadingXScale]] = 0.021
- [[fMouseHeadingSensitivityY]] = 0.03
- [[fMouseHeadingYScale]] = 0.021

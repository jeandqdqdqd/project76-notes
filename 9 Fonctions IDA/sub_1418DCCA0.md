---
type: "fonction IDA"
adresse: "0x1418DCCA0"
cheat_engine: "Project76Profile.exe+18DCCA0"
categorie: "PNJ et IA"
reglages: 10
explique: "Non"
---
# sub\_1418DCCA0

- IDA : `0x1418DCCA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+18DCCA0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatAngleTolerance]]
- `fCombatChargingfFlipThrowPopUpSpeed`
- `fCombatChargingfFlipThrowPopUpTime`
- `fCombatChargingFlipThrowDamageToThrownRef`
- `fCombatChargingFlipThrowMaxAngle`
- [[fCombatChargingFlipThrowMinUpSpeed]]
- `fCombatChargingFlipThrowRechargeMaxTime`
- `fCombatChargingFlipThrowRechargeMinTime`
- [[fCombatChargingFlipThrowRecheckPathTime]]
- `fCombatChargingFlipThrowSpeed`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(float *)(a1 + 40) = fCombatChargingFlipThrowRecheckPathTime + dword_14892C73C;
v47 = fmaxf( ((v29 * -0.5) * (COERCE_FLOAT(v44.m128_i32[0] & v45.m128_i32[0]) / v27)) - (v41 / (COERCE_FLOAT(v44.m128_i32[0] & v45.m128_i32[0]) / v27)), fCombatChargingFlipThrowMinUpSpeed) * v20;
```

Valeurs des réglages dans l’exe :

- [[fCombatChargingFlipThrowRecheckPathTime]] = 1
- [[fCombatChargingFlipThrowMinUpSpeed]] = 100

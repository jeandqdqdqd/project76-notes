---
type: "fonction IDA"
adresse: "0x142D8ABA0"
cheat_engine: "Project76Profile.exe+2D8ABA0"
categorie: "PNJ et IA"
reglages: 15
explique: "Non"
---
# sub\_142D8ABA0

- IDA : `0x142D8ABA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2D8ABA0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatMaintainOptimalRangeCheckPathTime]]
- `fCombatMaintainOptimalRangeDistanceMin`
- `fCombatMaintainOptimalRangeFullSpeedRadius`
- `fCombatMaintainOptimalRangeLateralAimAngleMax`
- `fCombatMaintainOptimalRangeLateralAimAngleMin`
- `fCombatMaintainOptimalRangeLateralRotateMult`
- `fCombatMaintainOptimalRangeLocationWidthMult`
- [[fCombatMaintainOptimalRangeMinBackwardDistance]]
- [[fCombatMaintainOptimalRangeMinForwardDistance]]
- `fCombatMaintainOptimalRangeOffsetAngle`
- `fCombatMaintainOptimalRangeOffsetMaxRotateMult`
- `fCombatMaintainOptimalRangeSwitchDirectionAimAngle`
- [[fCombatMaintainOptimalRangeSwitchDirectionAngle]]
- [[fCombatMaintainOptimalRangeSwitchDirectionThresholdAngle]]
- [[iCombatMaintainOptimalRangeLocationCount]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v23 = fminf(v22 - fCombatMaintainOptimalRangeMinForwardDistance, *((float *)&v85 + 1));
v23 = fmaxf(v22 + fCombatMaintainOptimalRangeMinBackwardDistance, v85);
if ( (v32 >= (fCombatMaintainOptimalRangeSwitchDirectionAngle * 0.017453292) || v33 <= ((fCombatMaintainOptimalRangeSwitchDirectionThresholdAngle * 0.017453292) + v32)) && v33 > (fCombatMaintainOptimalRangeSwitchDirectionAngle * 0.017453292) ) {
if ( (iCombatMaintainOptimalRangeLocationCount + 1) > 1 ) {
while ( v36 < iCombatMaintainOptimalRangeLocationCount + 1 );
```

Valeurs des réglages dans l’exe :

- [[fCombatMaintainOptimalRangeMinForwardDistance]] = 512
- [[fCombatMaintainOptimalRangeMinBackwardDistance]] = 64
- [[fCombatMaintainOptimalRangeSwitchDirectionAngle]] = 2
- [[fCombatMaintainOptimalRangeSwitchDirectionThresholdAngle]] = 1
- [[iCombatMaintainOptimalRangeLocationCount]] = 5

---
type: "fonction IDA"
adresse: "0x142CB5FA0"
cheat_engine: "Project76Profile.exe+2CB5FA0"
categorie: "Combat"
reglages: 5
explique: "Non"
---
# sub\_142CB5FA0

- IDA : `0x142CB5FA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2CB5FA0`
- Catégorie supposée : Combat

## Réglages lus

- [[fCombatAcquireObjectMinimumOffensiveScoreMult]]
- `fCombatAcquireObjectPickupSecondaryItemScoreMult`
- [[fCombatAcquireObjectScoreRatioMax]]
- [[fCombatAcquireTurretFindAmmoDistance]]
- `fCombatAcquireTurretTargetAngleThreshold`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
s014D224(v106, v13, *(_QWORD *)(a4 + 8), v6 + 112, fCombatAcquireTurretFindAmmoDistance);
if ( v48 > (fCombatAcquireObjectMinimumOffensiveScoreMult * *(float *)(a4 + 72)) ) {
if ( v51 < fCombatAcquireObjectScoreRatioMax ) v50 = ((v50 - *(float *)(a4 + 80)) * ((v51 - 1.0) / (fCombatAcquireObjectScoreRatioMax - 1.0))) + *(float *)(a4 + 80);
```

Valeurs des réglages dans l’exe :

- [[fCombatAcquireTurretFindAmmoDistance]] = 384
- [[fCombatAcquireObjectMinimumOffensiveScoreMult]] = 3
- [[fCombatAcquireObjectScoreRatioMax]] = 5

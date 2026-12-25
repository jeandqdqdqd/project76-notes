---
type: "fonction IDA"
adresse: "0x142CCAB40"
cheat_engine: "Project76Profile.exe+2CCAB40"
categorie: "PNJ et IA"
reglages: 10
explique: "Non"
---
# sub\_142CCAB40

- IDA : `0x142CCAB40` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2CCAB40`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatAvoidThreatCalculateThreatScoreTime]]
- `fCombatAvoidThreatCheckThreatInitialTime`
- `fCombatAvoidThreatCheckThreatTime`
- [[fCombatAvoidThreatGlanceTime]]
- `fCombatAvoidThreatSprintChance`
- `fCombatAvoidThreatSprintHealthPercentage`
- `fCombatAvoidThreatSprintMinDistance`
- `fCombatAvoidThreatSprintStopDistance`
- [[fCombatAvoidThreatThreatScorePercentage]]
- `fCombatAvoidThreatWaitTime`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( a1[2] != 0 || (s00C9AF5(qword_14853F088, v42, v42 + 112, v41, fCombatAvoidThreatCalculateThreatScoreTime, 0), v45 > 0.0) ) {
if ( (*(unsigned __int8 (__fastcall **)(_QWORD, _BYTE *))(*(_QWORD *)*a1 + 72LL))(*a1, v62) != 0 && (v47 = fCombatAvoidThreatThreatScorePercentage, s00C9AF5(qword_14853F088, v42, v62, v46, fCombatAvoidThreatCalculateThreatScoreTime, 0), v48 >= (v47 * *((float *)a1 + 10))) ) {
v23 = s00265FD( v34, *(_QWORD *)(*(_QWORD *)(*(_QWORD *)(v19 + 1328) + 360LL) + 112LL), 4, &v65, 0.0, fCombatAvoidThreatGlanceTime);
```

Valeurs des réglages dans l’exe :

- [[fCombatAvoidThreatCalculateThreatScoreTime]] = 2
- [[fCombatAvoidThreatThreatScorePercentage]] = 0.5
- [[fCombatAvoidThreatGlanceTime]] = 0.5

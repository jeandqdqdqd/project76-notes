---
type: "fonction IDA"
adresse: "0x141AFA5E0"
cheat_engine: "Project76Profile.exe+1AFA5E0"
categorie: "Autres"
reglages: 8
explique: "Non"
---
# sub\_141AFA5E0

- IDA : `0x141AFA5E0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+1AFA5E0`
- Catégorie supposée : Autres

## Réglages lus

- `bEyeProjectionDebug`
- [[fEyeDownMaximumSaccadeCoordOffset]]
- [[fEyeForceBlinkMaxTime]]
- [[fEyeForceBlinkMinTexCoordOffset]]
- `fEyeLeftRightMaximumSaccadeCoordOffset`
- [[fEyeProjectionDistance]]
- [[fEyeUpDownOffsetAtNeutralTexCoords]]
- [[fEyeUpMaximumSaccadeCoordOffset]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( *(_DWORD *)(v51 + 680) == 0 && fEyeForceBlinkMaxTime >= *(float *)(v51 + 684) ) {
if ( fabs(*(float *)(v15 * 8 + a3) - *(float *)(v52 + 12)) >= fEyeForceBlinkMinTexCoordOffset || fabs( (fEyeUpDownOffsetAtNeutralTexCoords + *(float *)((char *)&qword_1487BC0A0[v15] + v18 + 4)) - *(float *)(v52 + 16)) >= fEyeForceBlinkMinTexCoordOffset ) {
v37 = ((fEyeProjectionDistance * v36[32]) + (v34 * v36[28])) + (v33 * v36[36]);
v38 = ((v34 * v36[29]) + (fEyeProjectionDistance * v36[33])) + (v33 * v36[37]);
v39 = ((v34 * v36[30]) + (fEyeProjectionDistance * v36[34])) + (v33 * v36[38]);
```

Valeurs des réglages dans l’exe :

- [[fEyeForceBlinkMaxTime]] = 6
- [[fEyeForceBlinkMinTexCoordOffset]] = 0.04
- [[fEyeUpDownOffsetAtNeutralTexCoords]] = -0.01
- [[fEyeProjectionDistance]] = 600

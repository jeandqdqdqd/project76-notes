---
type: "fonction IDA"
adresse: "0x142EC8EB0"
cheat_engine: "Project76Profile.exe+2EC8EB0"
categorie: "Interface et Pip-Boy"
reglages: 14
explique: "Non"
---
# sub\_142EC8EB0

- IDA : `0x142EC8EB0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2EC8EB0`
- Catégorie supposée : Interface et Pip-Boy

## Réglages lus

- [[fLockCenterOffset|fLockCenterOffset:Interface]]
- [[fLockMaxAngle]]
- `fLockpickingBrightness:Interface`
- `fLockpickMenuLightDiffuseX:Interface`
- `fLockpickMenuLightDiffuseY:Interface`
- `fLockpickMenuLightDiffuseZ:Interface`
- `fLockpickMenuLightPosX:Interface`
- `fLockpickMenuLightPosY:Interface`
- `fLockpickMenuLightPosZ:Interface`
- `fLockpickMenuLightRadius:Interface`
- `fLockPositionX:Interface`
- [[fLockPositionY|fLockPositionY:Interface]]
- `fLockPositionYWide:Interface`
- `fLockPositionZ:Interface`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( (dword_148BAB784 / dword_148BAB788) <= 1.3333334 ) v18 = fLockPositionY;
v22 = v20 - (fLockCenterOffset * v21.m128_f32[0]);
v23 = v19 - (_mm_shuffle_ps(v21, v21, 1).m128_f32[0] * fLockCenterOffset);
v26 = (fLockCenterOffset * v25.m128_f32[0]) + v22;
*(float *)(v27 + 96) = (_mm_shuffle_ps(v25, v25, 1).m128_f32[0] * fLockCenterOffset) + v23;
```

Valeurs des réglages dans l’exe :

- [[fLockPositionY]] = -10
- [[fLockCenterOffset]] = 1.3

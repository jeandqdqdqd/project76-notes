---
type: "fonction IDA"
adresse: "0x142ECAA80"
cheat_engine: "Project76Profile.exe+2ECAA80"
categorie: "Interface et Pip-Boy"
reglages: 4
explique: "Non"
---
# sub\_142ECAA80

- IDA : `0x142ECAA80` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2ECAA80`
- Catégorie supposée : Interface et Pip-Boy

## Réglages lus

- [[fLockCenterOffset|fLockCenterOffset:Interface]]
- [[fLockMaxAngle]]
- [[fLockRotCenterOffsetX|fLockRotCenterOffsetX:Interface]]
- [[fLockRotCenterOffsetZ|fLockRotCenterOffsetZ:Interface]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v6 = fLockRotCenterOffsetX - a1[14].m128_f32[0];
v9 = fLockRotCenterOffsetZ - a1[14].m128_f32[2];
v20.m128_f32[0] = _mm_shuffle_ps(v19, v19, 1).m128_f32[0] * fLockCenterOffset;
v21.m128_f32[0] = v19.m128_f32[0] * fLockCenterOffset;
```

Valeurs des réglages dans l’exe :

- [[fLockRotCenterOffsetX]] = -0.2
- [[fLockRotCenterOffsetZ]] = 1.4
- [[fLockCenterOffset]] = 1.3

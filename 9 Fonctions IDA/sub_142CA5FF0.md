---
type: "fonction IDA"
adresse: "0x142CA5FF0"
cheat_engine: "Project76Profile.exe+2CA5FF0"
categorie: "Armes"
reglages: 1
explique: "Non"
---
# sub\_142CA5FF0

- IDA : `0x142CA5FF0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2CA5FF0`
- Catégorie supposée : Armes

## Réglages lus

- [[fProjectileLOSForceMult]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( (*(_BYTE *)(v9 + 68) & 5) != 0 || (LOBYTE(a4) = 1, v10 = *(int *)(v9 + 64) << 7, v11 = __m128_mm_unpacklo_epi16( __m128i0LL, __m128i*(unsigned __int64 *)(v10 + *(_QWORD *)(v8 + 280) + 32)), v12 = _mm_shuffle_ps(v11, v11, 255), v13 = _mm_rcp_ps(v12), v14 = _mm_andnot_ps( _mm_cmpeq_ps(v12, __m1280LL), _mm_mul_ps(_mm_sub_ps(__m128xmmword_1467EE1D0, _mm_mul_ps(v13, v12)), v13)).m128_f32[0], v15 = s007F077(v10, v6, v8, a4), v14 >= (fProjectileLOSForceMult * v15)) ) {
```

Valeurs des réglages dans l’exe :

- [[fProjectileLOSForceMult]] = 0.75

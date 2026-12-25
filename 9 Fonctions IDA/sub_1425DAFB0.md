---
type: "fonction IDA"
adresse: "0x1425DAFB0"
cheat_engine: "Project76Profile.exe+25DAFB0"
categorie: "PNJ et IA"
reglages: 2
explique: "Non"
---
# sub\_1425DAFB0

- IDA : `0x1425DAFB0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+25DAFB0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- `bFastTravelRestrictionsEnabled:General`
- [[fServerRespawnTeammateSearchRadius]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( v6 != 0 || (v28 = _mm_sub_ps(v13[7], a2[7]), v18 = _mm_mul_ps(v28, v28), v19 = _mm_shuffle_ps(v18, v18, 153), ((v18.m128_f32[0] + v19.m128_f32[0]) + _mm_shuffle_ps(v19, v19, 85).m128_f32[0]) >= (fServerRespawnTeammateSearchRadius * fServerRespawnTeammateSearchRadius)) ) {
```

Valeurs des réglages dans l’exe :

- [[fServerRespawnTeammateSearchRadius]] = 500

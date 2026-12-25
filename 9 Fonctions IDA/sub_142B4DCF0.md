---
type: "fonction IDA"
adresse: "0x142B4DCF0"
cheat_engine: "Project76Profile.exe+2B4DCF0"
categorie: "Armes"
reglages: 3
explique: "Non"
---
# sub\_142B4DCF0

- IDA : `0x142B4DCF0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2B4DCF0`
- Catégorie supposée : Armes

## Réglages lus

- [[fExplosionLOSBuffer]]
- `fExplosionLOSBufferDistance`
- `iExplosionDebug`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( a5->m128_f32[2] >= -0.98 || fsqrt(((v38 * v38) + (v37 * v37)) + (v39 * v39)) >= fExplosionLOSBuffer ) {
```

Valeurs des réglages dans l’exe :

- [[fExplosionLOSBuffer]] = 3

---
type: "fonction IDA"
adresse: "0x142B4FBE0"
cheat_engine: "Project76Profile.exe+2B4FBE0"
categorie: "Armes"
reglages: 6
explique: "Non"
---
# sub\_142B4FBE0

- IDA : `0x142B4FBE0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2B4FBE0`
- Catégorie supposée : Armes

## Réglages lus

- [[fExplosionForceClutterUpBias]]
- `fExplosionForceMultAngular`
- `fExplosionForceMultLinear`
- `fExplosionMaxImpulse`
- `fExplosionSourceRefMult`
- `fMaxLinearSpeedAfterExplosion:Explosion`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( v12 == 8 || (v12 - 32) <= 1 ) v66.m128_f32[2] = v66.m128_f32[2] + fExplosionForceClutterUpBias;
```

Valeurs des réglages dans l’exe :

- [[fExplosionForceClutterUpBias]] = 0.5

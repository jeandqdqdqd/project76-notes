---
type: "fonction IDA"
adresse: "0x144CAA0E0"
cheat_engine: "Project76Profile.exe+4CAA0E0"
categorie: "Déplacement des PNJ"
reglages: 1
explique: "Non"
---
# sub\_144CAA0E0

- IDA : `0x144CAA0E0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+4CAA0E0`
- Catégorie supposée : Déplacement des PNJ

## Réglages lus

- [[fPathingFaceTargetLenToSourcePadScale|fPathingFaceTargetLenToSourcePadScale:Pathfinding]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( fsqrt((v14 * v14) + (v13 * v13)) <= (fsqrt(v17 + (v16.m128_f32[0] * v16.m128_f32[0])) * fPathingFaceTargetLenToSourcePadScale) ) {
```

Valeurs des réglages dans l’exe :

- [[fPathingFaceTargetLenToSourcePadScale]] = 1.25

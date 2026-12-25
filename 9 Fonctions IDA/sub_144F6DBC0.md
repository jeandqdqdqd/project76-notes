---
type: "fonction IDA"
adresse: "0x144F6DBC0"
cheat_engine: "Project76Profile.exe+4F6DBC0"
categorie: "Graphismes"
reglages: 3
explique: "Non"
---
# sub\_144F6DBC0

- IDA : `0x144F6DBC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+4F6DBC0`
- Catégorie supposée : Graphismes

## Réglages lus

- [[fBeginLODDistMax|fBeginLODDistMax:PSysLOD]]
- [[fEndEmitScaleMax|fEndEmitScaleMax:PSysLOD]]
- [[fEndLODDistMax|fEndLODDistMax:PSysLOD]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v6 = fminf(*(float *)(a1 + 48), fBeginLODDistMax);
v8 = fminf(*(float *)(a1 + 52), fEndLODDistMax);
v5 = fminf(*(float *)(a1 + 56), fEndEmitScaleMax);
```

Valeurs des réglages dans l’exe :

- [[fBeginLODDistMax]] = 0.456
- [[fEndLODDistMax]] = 0.259
- [[fEndEmitScaleMax]] = 0.16

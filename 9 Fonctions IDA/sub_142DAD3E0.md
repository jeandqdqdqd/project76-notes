---
type: "fonction IDA"
adresse: "0x142DAD3E0"
cheat_engine: "Project76Profile.exe+2DAD3E0"
categorie: "Combat"
reglages: 1
explique: "Non"
---
# sub\_142DAD3E0

- IDA : `0x142DAD3E0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2DAD3E0`
- Catégorie supposée : Combat

## Réglages lus

- [[fCombatPathingLocationCenterOffsetMult]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v23 = (v44 + (v15 * (v47 - v44))) + (((((*(float *)(v19 + 12LL * *(unsigned __int16 *)(v18 + 24LL * v9 + 2)) + *(float *)(v19 + 12LL * *(unsigned __int16 *)(v18 + 24LL * v9))) + *(float *)(v19 + 12 * v20)) * 0.333333) - (v44 + (v15 * (v47 - v44)))) * fCombatPathingLocationCenterOffsetMult);
v24 = v17 + (fCombatPathingLocationCenterOffsetMult * v22);
v25 = v16 + (fCombatPathingLocationCenterOffsetMult * v21);
```

Valeurs des réglages dans l’exe :

- [[fCombatPathingLocationCenterOffsetMult]] = 0.02

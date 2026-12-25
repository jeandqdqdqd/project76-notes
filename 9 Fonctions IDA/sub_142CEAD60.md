---
type: "fonction IDA"
adresse: "0x142CEAD60"
cheat_engine: "Project76Profile.exe+2CEAD60"
categorie: "Combat"
reglages: 1
explique: "Non"
---
# sub\_142CEAD60

- IDA : `0x142CEAD60` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2CEAD60`
- Catégorie supposée : Combat

## Réglages lus

- [[fCombatPathingLocationCenterOffsetMult]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v24 = (v45 + (v16 * (v48 - v45))) + (((((*(float *)(v20 + 12LL * *(unsigned __int16 *)(v19 + 24LL * v10 + 2)) + *(float *)(v20 + 12LL * *(unsigned __int16 *)(v19 + 24LL * v10))) + *(float *)(v20 + 12 * v21)) * 0.333333) - (v45 + (v16 * (v48 - v45)))) * fCombatPathingLocationCenterOffsetMult);
v25 = v18 + (fCombatPathingLocationCenterOffsetMult * v23);
v26 = v17 + (fCombatPathingLocationCenterOffsetMult * v22);
```

Valeurs des réglages dans l’exe :

- [[fCombatPathingLocationCenterOffsetMult]] = 0.02

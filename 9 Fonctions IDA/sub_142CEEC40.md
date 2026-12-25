---
type: "fonction IDA"
adresse: "0x142CEEC40"
cheat_engine: "Project76Profile.exe+2CEEC40"
categorie: "PNJ et IA"
reglages: 3
explique: "Non"
---
# sub\_142CEEC40

- IDA : `0x142CEEC40` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2CEEC40`
- Catégorie supposée : PNJ et IA

## Réglages lus

- `fCombatPathingAddNodeMaxCost`
- [[fCombatPathingTeleportCost]]
- [[fCombatPathingTeleportHavokSearchDistance]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( ((*(_BYTE *)(v12 + 210) & 0x10) == 0 || ((((v16 - *(float *)(v12 + 104)) * (v16 - *(float *)(v12 + 104))) + ((v17 - *(float *)(v12 + 108)) * (v17 - *(float *)(v12 + 108)))) + ((v18 - *(float *)(v12 + 112)) * (v18 - *(float *)(v12 + 112)))) < (fCombatPathingTeleportHavokSearchDistance * fCombatPathingTeleportHavokSearchDistance)) && s0142DFB(v12, v47) != 0 ) {
```

Valeurs des réglages dans l’exe :

- [[fCombatPathingTeleportHavokSearchDistance]] = 2048

---
type: "fonction IDA"
adresse: "0x142D2AFA0"
cheat_engine: "Project76Profile.exe+2D2AFA0"
categorie: "PNJ et IA"
reglages: 1
explique: "Non"
---
# sub\_142D2AFA0

- IDA : `0x142D2AFA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2D2AFA0`
- Catégorie supposée : PNJ et IA

## Réglages lus

- [[fCombatPathingTunnelHavokSearchDistance]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( ((*(_BYTE *)(v5 + 210) & 0x10) == 0 || ((((v17 - *(float *)(v5 + 104)) * (v17 - *(float *)(v5 + 104))) + ((v18 - *(float *)(v5 + 108)) * (v18 - *(float *)(v5 + 108)))) + ((v19 - *(float *)(v5 + 112)) * (v19 - *(float *)(v5 + 112)))) < (fCombatPathingTunnelHavokSearchDistance * fCombatPathingTunnelHavokSearchDistance)) && s0142DFB(v5, v26) != 0 ) {
```

Valeurs des réglages dans l’exe :

- [[fCombatPathingTunnelHavokSearchDistance]] = 2048

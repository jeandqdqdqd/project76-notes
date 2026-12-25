---
type: "fonction IDA"
adresse: "0x144EFA2D0"
cheat_engine: "Project76Profile.exe+4EFA2D0"
categorie: "Modes de jeu"
reglages: 3
explique: "Non"
---
# sub\_144EFA2D0

- IDA : `0x144EFA2D0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+4EFA2D0`
- Catégorie supposée : Modes de jeu

## Réglages lus

- [[fStormWallAlphaCutOff|fStormWallAlphaCutOff:Babylon]]
- [[fStormWallAlphaFadeOff|fStormWallAlphaFadeOff:Babylon]]
- [[fStormWallUVSeamLerpStart|fStormWallUVSeamLerpStart:Babylon]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(_DWORD *)(a1 + 12) = fStormWallAlphaFadeOff;
*(float *)a1 = v6 - fStormWallUVSeamLerpStart;
*(_DWORD *)(a1 + 8) = fStormWallAlphaCutOff;
```

Valeurs des réglages dans l’exe :

- [[fStormWallAlphaFadeOff]] = 0.12
- [[fStormWallUVSeamLerpStart]] = 0.07
- [[fStormWallAlphaCutOff]] = 0.95

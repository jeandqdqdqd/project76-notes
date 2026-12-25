---
type: "fonction IDA"
adresse: "0x144F4AAA0"
cheat_engine: "Project76Profile.exe+4F4AAA0"
categorie: "Graphismes"
reglages: 3
explique: "Non"
---
# sub\_144F4AAA0

- IDA : `0x144F4AAA0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+4F4AAA0`
- Catégorie supposée : Graphismes

## Réglages lus

- `bEnlightenDebugData:EnlightenDebug`
- [[fProbesAtlassesExplorerSpacing|fProbesAtlassesExplorerSpacing:Enlighten]]
- [[uProbesAtlassesExplorerVolumeSize|uProbesAtlassesExplorerVolumeSize:Enlighten]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v17 = (uProbesAtlassesExplorerVolumeSize | 1) / 2;
v25 = ((v22 - 2) * fProbesAtlassesExplorerSpacing) + a2[26];
v26 = ((v21 - v17) * fProbesAtlassesExplorerSpacing) + a2[25];
*v24 = ((v20 - v17) * fProbesAtlassesExplorerSpacing) + a2[24];
v29 = ((v22 - 1) * fProbesAtlassesExplorerSpacing) + a2[26];
v30 = ((v21 - v17) * fProbesAtlassesExplorerSpacing) + a2[25];
*v28 = ((v20 - v17) * fProbesAtlassesExplorerSpacing) + a2[24];
v33 = (v22 * fProbesAtlassesExplorerSpacing) + a2[26];
v34 = ((v21 - v17) * fProbesAtlassesExplorerSpacing) + a2[25];
*v32 = ((v20 - v17) * fProbesAtlassesExplorerSpacing) + a2[24];
v37 = ((v22 + 1) * fProbesAtlassesExplorerSpacing) + a2[26];
v38 = ((v21 - v17) * fProbesAtlassesExplorerSpacing) + a2[25];
*v36 = ((v20 - v17) * fProbesAtlassesExplorerSpacing) + a2[24];
v41 = ((v13 - v17) * fProbesAtlassesExplorerSpacing) + a2[26];
v42 = ((v21 - v17) * fProbesAtlassesExplorerSpacing) + a2[25];
*v40 = ((v20 - v17) * fProbesAtlassesExplorerSpacing) + a2[24];
```

Valeurs des réglages dans l’exe :

- [[uProbesAtlassesExplorerVolumeSize]] = 5
- [[fProbesAtlassesExplorerSpacing]] = 50

---
type: "fonction IDA"
adresse: "0x144EF3CC0"
cheat_engine: "Project76Profile.exe+4EF3CC0"
categorie: "Graphismes"
reglages: 3
explique: "Non"
---
# sub\_144EF3CC0

- IDA : `0x144EF3CC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+4EF3CC0`
- Catégorie supposée : Graphismes

## Réglages lus

- `bEnableEnvProbeHack:Display`
- [[fWorkshopOcclusionFilteringScale|fWorkshopOcclusionFilteringScale:Enlighten]]
- [[fWorkshopOcclusionNormalShiftScale|fWorkshopOcclusionNormalShiftScale:Enlighten]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(_DWORD *)(v47 + 4 * v48 + 8) = fWorkshopOcclusionFilteringScale;
*(_DWORD *)(v47 + 4 * v48 + 12) = fWorkshopOcclusionNormalShiftScale;
```

Valeurs des réglages dans l’exe :

- [[fWorkshopOcclusionFilteringScale]] = 0.001
- [[fWorkshopOcclusionNormalShiftScale]] = 20

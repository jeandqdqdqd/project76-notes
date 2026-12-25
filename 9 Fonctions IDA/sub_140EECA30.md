---
type: "fonction IDA"
adresse: "0x140EECA30"
cheat_engine: "Project76Profile.exe+EECA30"
categorie: "Atelier et CAMP"
reglages: 2
explique: "Non"
---
# sub\_140EECA30

- IDA : `0x140EECA30` (touche **G**)
- Cheat Engine : `Project76Profile.exe+EECA30`
- Catégorie supposée : Atelier et CAMP

## Réglages lus

- [[fWorkshopShaderOutlineThickness|fWorkshopShaderOutlineThickness:Workshop]]
- [[fWorkshopShaderScanlineFrequency|fWorkshopShaderScanlineFrequency:Workshop]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(_DWORD *)(v14 + 100) = fWorkshopShaderOutlineThickness;
*(_DWORD *)(v15 + 92) = fWorkshopShaderScanlineFrequency;
```

Valeurs des réglages dans l’exe :

- [[fWorkshopShaderOutlineThickness]] = 1
- [[fWorkshopShaderScanlineFrequency]] = 180

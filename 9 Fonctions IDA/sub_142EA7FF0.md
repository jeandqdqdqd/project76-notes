---
type: "fonction IDA"
adresse: "0x142EA7FF0"
cheat_engine: "Project76Profile.exe+2EA7FF0"
categorie: "Interface et Pip-Boy"
reglages: 12
explique: "Non"
---
# sub\_142EA7FF0

- IDA : `0x142EA7FF0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2EA7FF0`
- Catégorie supposée : Interface et Pip-Boy

## Réglages lus

- [[fHUDOpacity]]
- `fUIPowerArmorGeometry_TranslateX21x9:Interface`
- `fUIPowerArmorGeometry_TranslateX:Interface`
- `fUIPowerArmorGeometry_TranslateY21x9:Interface`
- `fUIPowerArmorGeometry_TranslateY:Interface`
- `fUIPowerArmorGeometry_TranslateZ21x9:Interface`
- `fUIPowerArmorGeometry_TranslateZ:Interface`
- `iSize H:Display`
- `iSize W:Display`
- `sFlatModelMaterial:Interface`
- `sFlatModelMaterial_Shadow:Interface`
- `sFlatModelMesh_Shadow:Interface`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(_DWORD *)(v5 + 16) = fHUDOpacity;
```

Valeurs des réglages dans l’exe :

- [[fHUDOpacity]] = 1

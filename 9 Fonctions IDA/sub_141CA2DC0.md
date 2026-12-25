---
type: "fonction IDA"
adresse: "0x141CA2DC0"
cheat_engine: "Project76Profile.exe+1CA2DC0"
categorie: "Réseau et serveur"
reglages: 5
explique: "Non"
---
# sub\_141CA2DC0

- IDA : `0x141CA2DC0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+1CA2DC0`
- Catégorie supposée : Réseau et serveur

## Réglages lus

- [[fBoundaryBorderOffset|fBoundaryBorderOffset:QuickPlay]]
- `fBoundaryTerrainAdaptStep:QuickPlay`
- `sBoundaryTopColor:QuickPlay`
- `sQPBoundaryExteriorColorHex`
- `sQPBoundaryInteriorColorHex`

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
v72 = v15 + fBoundaryBorderOffset;
v78 = v23 + fBoundaryBorderOffset;
v24 = v38 + fBoundaryBorderOffset;
```

Valeurs des réglages dans l’exe :

- [[fBoundaryBorderOffset]] = -30

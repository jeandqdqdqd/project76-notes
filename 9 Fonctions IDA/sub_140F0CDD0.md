---
type: "fonction IDA"
adresse: "0x140F0CDD0"
cheat_engine: "Project76Profile.exe+F0CDD0"
categorie: "Atelier et CAMP"
reglages: 2
explique: "Non"
---
# sub\_140F0CDD0

- IDA : `0x140F0CDD0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+F0CDD0`
- Catégorie supposée : Atelier et CAMP

## Réglages lus

- `fPointInFrustumRadius:Workshop`
- [[fWorkshopShapeCastMinNormal|fWorkshopShapeCastMinNormal:Workshop]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( v9 != 0 && fabs(*(float *)(a2 + 24)) > fWorkshopShapeCastMinNormal ) {
```

Valeurs des réglages dans l’exe :

- [[fWorkshopShapeCastMinNormal]] = 0.7

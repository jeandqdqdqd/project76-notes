---
type: "fonction IDA"
adresse: "0x1424DDBF0"
cheat_engine: "Project76Profile.exe+24DDBF0"
categorie: "Magie, chimie et effets"
reglages: 1
explique: "Non"
---
# sub\_1424DDBF0

- IDA : `0x1424DDBF0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+24DDBF0`
- Catégorie supposée : Magie, chimie et effets

## Réglages lus

- [[iMagicLightMaxCount]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( *(_QWORD *)(v1 + 184) == 0 && v11 != 0 && s002181E(v11) == 0 && dword_14883C3B4 <= iMagicLightMaxCount ) {
```

Valeurs des réglages dans l’exe :

- [[iMagicLightMaxCount]] = 4

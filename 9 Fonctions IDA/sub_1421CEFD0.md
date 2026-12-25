---
type: "fonction IDA"
adresse: "0x1421CEFD0"
cheat_engine: "Project76Profile.exe+21CEFD0"
categorie: "Interface et Pip-Boy"
reglages: 1
explique: "Non"
---
# sub\_1421CEFD0

- IDA : `0x1421CEFD0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+21CEFD0`
- Catégorie supposée : Interface et Pip-Boy

## Réglages lus

- [[iHUDElementDisplayTimeShort]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
*(_DWORD *)(a1 + 408) = iHUDElementDisplayTimeShort;
```

Valeurs des réglages dans l’exe :

- [[iHUDElementDisplayTimeShort]] = 2500

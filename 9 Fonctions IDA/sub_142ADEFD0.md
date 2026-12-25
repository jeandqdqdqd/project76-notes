---
type: "fonction IDA"
adresse: "0x142ADEFD0"
cheat_engine: "Project76Profile.exe+2ADEFD0"
categorie: "Commandes"
reglages: 1
explique: "Non"
---
# sub\_142ADEFD0

- IDA : `0x142ADEFD0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2ADEFD0`
- Catégorie supposée : Commandes

## Réglages lus

- [[fAlternateFurnitureExitDelay|fAlternateFurnitureExitDelay:Controls]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( fAlternateFurnitureExitDelay <= *(float *)(a2 + 60) ) {
```

Valeurs des réglages dans l’exe :

- [[fAlternateFurnitureExitDelay]] = 0.4

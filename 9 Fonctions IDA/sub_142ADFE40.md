---
type: "fonction IDA"
adresse: "0x142ADFE40"
cheat_engine: "Project76Profile.exe+2ADFE40"
categorie: "Commandes"
reglages: 1
explique: "Non"
---
# sub\_142ADFE40

- IDA : `0x142ADFE40` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2ADFE40`
- Catégorie supposée : Commandes

## Réglages lus

- [[fReloadReadyDelay|fReloadReadyDelay:Controls]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( fReloadReadyDelay <= *(float *)(a2 + 60) ) {
```

Valeurs des réglages dans l’exe :

- [[fReloadReadyDelay]] = 0.4

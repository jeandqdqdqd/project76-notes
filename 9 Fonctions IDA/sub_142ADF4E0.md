---
type: "fonction IDA"
adresse: "0x142ADF4E0"
cheat_engine: "Project76Profile.exe+2ADF4E0"
categorie: "Autres"
reglages: 1
explique: "Non"
---
# sub\_142ADF4E0

- IDA : `0x142ADF4E0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2ADF4E0`
- Catégorie supposée : Autres

## Réglages lus

- [[fThrowDelay]]

## Messages envoyés

- [[RequestPlaySoundForNearbyPlayersMsg]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( fThrowDelay <= *(float *)(a2 + 60) ) {
```

Valeurs des réglages dans l’exe :

- [[fThrowDelay]] = 0.3

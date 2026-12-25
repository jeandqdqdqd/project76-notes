---
type: "fonction IDA"
adresse: "0x141B2ECE0"
cheat_engine: "Project76Profile.exe+1B2ECE0"
categorie: "Armure et dégâts"
reglages: 1
explique: "Non"
---
# sub\_141B2ECE0

- IDA : `0x141B2ECE0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+1B2ECE0`
- Catégorie supposée : Armure et dégâts

## Réglages lus

- [[fPowerArmorLowBatterySoundThreshold]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( v11 && *((float *)&v21 + 1) >= fPowerArmorLowBatterySoundThreshold && v9 < fPowerArmorLowBatterySoundThreshold && s0093FC2(v7) != 0 ) {
```

Valeurs des réglages dans l’exe :

- [[fPowerArmorLowBatterySoundThreshold]] = 25

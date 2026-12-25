---
type: "fonction IDA"
adresse: "0x142B8FDE0"
cheat_engine: "Project76Profile.exe+2B8FDE0"
categorie: "VATS"
reglages: 1
explique: "Non"
---
# sub\_142B8FDE0

- IDA : `0x142B8FDE0` (touche **G**)
- Cheat Engine : `Project76Profile.exe+2B8FDE0`
- Catégorie supposée : VATS

## Réglages lus

- [[fVATSCriticalChargeLimit]]

## Messages envoyés

- [[RequestCriticalVATSMsg]]

## Calcul vu dans IDA

Texte brut, non traduit. Les noms comme `v15` sont inventés par IDA.

```c
if ( *(float *)(v4 + 2664) >= fVATSCriticalChargeLimit && s00555D8(v4) != 0 ) {
```

Valeurs des réglages dans l’exe :

- [[fVATSCriticalChargeLimit]] = 100
